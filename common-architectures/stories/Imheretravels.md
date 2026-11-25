# ImHereTravels: Architecture Story

> **Last updated:** 2026-11-25 · **Status:** current · Diagram: `prod-architectures.drawio`, page `Imheretravels`

## 1. What I built and for whom

ImHereTravels runs small-group tours, mostly for customers in the UK and Ireland. I built the platform the business runs on: a staff back office (bookings, tours, payment plans, enquiries, email automation) and the public form where customers pay a deposit. It replaced spreadsheets and Apps Script. I led a core team of two to three developers and owned the architecture. Work started in August 2025, and the repo now has about 970 commits from 8 contributors in total. The constraints:
- **Budget:** infrastructure under $50 a month.
- **Compliance:** PII and passport data fall under UK GDPR, and payments had to keep card data out of our PCI scope.
- **Deadline:** slot holds and rate limits had to be live before the Black Friday Sale 2026 opened.

## 2. Architecture in one paragraph

A Next.js 16 app on Vercel (`admin.imheretravels.com`) serves the staff UI, the public form and about 120 API routes. Firebase is the backend: Auth, Firestore and Storage. Cloud Functions (2nd gen, Singapore) react to Firestore changes and run the scheduled jobs. For a deposit, the API creates a Stripe PaymentIntent and the card goes straight to Stripe. A signed webhook then writes the payment and the booking, and a Firestore trigger emails the confirmation through the Gmail API. Twice a week, a function exports 14 core collections to Storage and to a locked S3 bucket in a separate AWS account. A daily Lambda checks each run.

### Diagram (simplified)

Numbers match the arrows on the `Imheretravels-Simplified` page and the 60-second narration below.

```text
 [Customers + staff] --1 HTTPS--> +---------- Vercel ----------+             [Stripe]
                                  | Next.js: UI + API routes   | --3 intent-->   |
                                  | (server-side role checks)  | <--4 signed webhook
                                  +----------------------------+
                                        | 5 write (firebase-admin)
                                        v
            +------- Google Cloud . Firebase (Singapore) --------+
            | [Firebase Auth]   [Firestore] --6--> [Cloud        |--7 email--> [Gmail API]
            |  staff sign-in    bookings,  trigger  Functions]   |
            |                   payments                         |
            +----------------------------------------------------+
                        | backup 2x/week: Google ID token -> STS, PutObject-only role
                        v
            [AWS 2nd account: S3, Object Lock 30 days] <-- daily Lambda check

 CI/CD: GitHub push --> Vercel build --> prod   (functions, rules, Terraform deployed by hand)
```

## 3. Key decisions and trade-offs

**Managed serverless.** A small team with no ops role and under $50 a month → VMs, containers or serverless → Vercel + Firebase, functions capped at 10 instances → nothing to patch, and cost follows usage → the cost is platform limits and Firebase lock-in.

**Server writes through firebase-admin.** API routes used the browser SDK, so the rules had to stay open → keep the rules open or move the server code → I moved writes behind a server-side `requireStaff` check and shipped default-deny rules with emulator tests → the database is no longer open to anyone holding the public config → the cost was a migration across dozens of routes.

**Stripe-hosted card entry and an idempotent webhook.** Card data never touches my servers, which keeps PCI scope small. The webhook verifies the signature and checks for an existing booking link rather than the payment status, so Stripe's retries can finish a half-done delivery without duplicates. The cost is a more complex state machine; a payment whose sale slots were already taken is refunded.

**Keyless cross-cloud backup.** A backup in the same project dies with it → a second GCP project or another cloud → AWS. The function trades a Google-signed ID token at STS for a one-hour, PutObject-only role, and compliance-mode Object Lock blocks deletion for 30 days → about $0–0.10 a month → the cost was learning two IAM models.

**One region.** I rely on Google's multi-zone services in asia-southeast1 and accept the regional risk instead of paying for multi-region.

## 4. Security

Every staff API route verifies the Firebase ID token and checks role (admin, agent or read-only viewer) and approval on the server. Firestore and Storage rules deny by default, and passports are server-only, which supports UK GDPR data minimisation. Public sale APIs have a CORS allowlist and Firestore-backed rate limits. Secrets live in Vercel env vars and per-project function `.env` files. TLS is used everywhere, with provider encryption at rest. **Next:** Secret Manager, a service account per function, workload identity instead of the firebase-admin key on Vercel, and bot protection on the public form.

## 5. Reliability and operations

A push to `main` deploys to Vercel, and rollback means promoting the previous deployment. I deploy functions, rules and Terraform by hand, and run tests locally because there is no CI gate yet. Logs go to Vercel and Cloud Logging. The backup monitor alerts on a missing, stale or failed run, and an alarm covers the monitor itself. That alert topic still has no subscriber. The first off-site run copied 6,440 documents with zero failures. If Stripe is down, no deposits come in; webhooks retry once it recovers. If Gmail fails, the booking still saves and the failure is logged, but nothing retries automatically, so staff resend the email.

## 6. How I approached problems

**Locking down without an outage.** The test-mode rules had an expiry date, and default-deny would have broken the Stripe webhook. I extended the deadline and listed every server path still using the browser SDK. I moved each one to firebase-admin, then switched the rules with emulator tests to back them.

**Random staff 401s.** On warm instances, a sale route sometimes created a named admin app first. After that, a `getApps().length` check skipped creating the default app, and token verification threw. Looking up the default app by name fixed it.

**A disputed booking.** In July 2026 a customer said she never made a booking. I pulled the evidence read-only from Stripe and Firestore: three attempts on three cards from Irish banks, normal risk scores, no disputes. The root cause was ours. The form accepts any email with no proof of ownership. I wrote an incident report and a customer data disclosure policy for staff, so nobody quotes card details back to a customer.

## 7. What I'd do at 10× scale

- GitHub Actions running unit and rules tests, deploying through workload identity federation.
- Cloud Tasks for retried, idempotent email sends, and a transactional email provider instead of Gmail's daily quota.
- Uptime and error alerting.
- Vercel's region pinned next to Firestore.
- Firestore point-in-time recovery.

## 8. Request lifecycle: a customer pays a deposit

1. **TLS and edge.** The browser opens `admin.imheretravels.com/reservation-booking-form`. Vercel terminates TLS and serves the page. The form reads `tourPackages` and `paymentTerms` straight from Firestore, the only collections the rules open to the public.
2. **Create the intent.** The form calls `POST /api/stripe-payments/init-payment`, a Node route on Vercel. If the payment doc already has an intent, the route reuses it. Otherwise it creates a GBP PaymentIntent with an idempotency key and writes the `stripePayments` doc through firebase-admin. Sale bookings use a key built from the hold ID, so a retried create returns the same intent.
3. **Card to Stripe.** The Stripe Payment Element runs in Stripe's iframe and confirms the card. Card data never reaches Vercel.
4. **Webhook.** Stripe posts `payment_intent.succeeded`. The route verifies the signature on the raw body, finds the payment by intent ID, marks it `reserve_paid` and creates the bookings. The browser may call `/create-booking` at the same moment, so a creation lock (`api` or `webhook`) stops both from writing. A lock older than 5 minutes counts as abandoned and is taken over. If creation fails, the handler records `booking.creationError` and returns 500 so Stripe retries. If the sale slots were taken, it refunds with a fixed idempotency key and returns 200.
5. **After the response.** Next.js `after()` emails the team about the deposit, so the webhook answers Stripe without waiting.
6. **Trigger and email.** The `stripePayments` update fires `onReservationPaid` in asia-southeast1 (540 s timeout, 1 GiB). It sends Reservation Confirmed through the Gmail API with an OAuth refresh token. I did this in a trigger, not the webhook, because sending can outlast the webhook's time limit.

Retries live in two places: Stripe's webhook redelivery and the creation lock. Nothing in `vercel.json` pins the region, so each Firestore call from Vercel travels to Singapore.

**A Black Friday claim adds one step before 2.** The sale page on www calls `POST /api/public/sale/claim` cross-origin. The route answers only allowlisted origins (preflight cached for 600 s), checks the per-IP and per-email limits, then runs a transaction on the tour's inventory doc. The winner gets a hold with a timer and a hold token that the browser sends back in `X-Hold-Token`. The server stores only a SHA-256 hash of the token and compares in constant time. An expired hold is not cleaned up by a cron. The next claim takes its slots and cancels its PaymentIntent.

**A staff save is shorter.** The browser sends the Firebase ID token as a Bearer header. `requireStaff` verifies it with firebase-admin, loads the caller's `users` doc and checks `isApproved` and the role. Only then does the route write through the admin SDK. A viewer gets 403 on anything but the GET routes behind their pages.

## 9. Data and storage

- **Firestore (prod project `imheretravels-a3f81`, plus `imheretravels-dev`).** `bookings`, `stripePayments`, `tourPackages`, `paymentTerms`, `users`, `emailTemplates`, `scheduledEmails`, `bookingVersions` (my version history for booking edits), and the sale collections `saleEvents/{id}/inventory`, `saleHolds` and `saleRateLimits`.
- **Tenancy.** One company, one database. Separation is by role, not tenant. Admin and agent can write operational data; a viewer reads a fixed list of collections. 29 collections are closed to every client, staff included: `users` (own rules), `guestPassportData`, the sale collections, enquiries, and the customer-portal collections.
- **Storage.** Tour images, `traveller-documents/` and `partner-applications/` (server-only; staff get short-lived signed URLs), and `firestore-exports/prod/YYYY/MM/DD/`.
- **Backups.** Mon and Thu at 02:00 Manila. Each collection goes to Storage as JSON, then the same bytes go to S3 with a SHA-256 checksum. A summary file records counts, errors and off-site failures.
- **Retention.** S3 locks each version for 30 days in compliance mode, expires backups after 90 days, removes noncurrent versions once their lock ends, and aborts incomplete uploads after a day. The Storage exports have no cleanup in code. Rate-limit docs carry an `expiresAt`, but no TTL policy is defined in `firestore.indexes.json`.
- **Auth.** Firebase Auth holds staff accounts. A new account creates its own `users` doc, unapproved, and only an approved admin can approve it or change a role. The rules block users from editing their own `role`, `isApproved` or `permissions`.
- **Data fixes.** Migrations have dry-run and rollback scripts. Fix scripts write a rollback JSON snapshot before they change money fields.

## 10. Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| Leaked firebase-admin key on Vercel | Env var only; `server-only` modules; the app refuses to start if the key's project differs from the client project | Long-lived key. Next: workload identity federation |
| Data exposure through the browser SDK | Default-deny Firestore and Storage rules, 18 emulator test cases, passport data server-only | Staff still read and write operational collections from the browser. Next: tighter rules per collection |
| Forged or replayed Stripe webhook | Signature check on the raw body; booking-link check makes replays harmless | Low |
| Abuse or cost on the public sale API | CORS allowlist; 12 claims per IP and 6 per email per 10 minutes; functions capped at 10 instances | The limiter fails open if Firestore is down; CORS is not auth. Next: bot protection |
| Bookings made under someone else's email | Email domain check and typo hint (Nov 2026) | No proof of email ownership before payment. Next: a one-time code before Stripe |
| Leaked Gmail OAuth token | Refresh token kept in per-project functions `.env`, never in the browser | Plain env file. Next: Secret Manager |
| Supply chain and deploys | Lockfiles committed (`package-lock.json`, `.terraform.lock.hcl`); Terraform pins the AWS account | No CI, no dependency scanning; deploys from a laptop. Next: GitHub Actions with OIDC |
| Backup deletion or tampering | Write-only role, compliance Object Lock, deny on retention changes, TLS-only bucket policy | Any function on the shared compute service account can mint the token. Next: a dedicated service account |

## 11. Cost breakdown

| Component | Monthly cost | Source |
|---|---|---|
| Vercel (Next.js UI + API) | Hobby plan, no plan fee | Commit history (Hobby blocked non-owner deploys) |
| Firebase: Firestore, Functions, Storage, Scheduler, Auth | [ASK DAVID: monthly Firebase / GCP bill] | Not in the repo |
| AWS off-site backup (S3, Lambda, SNS, CloudWatch) | About $0–0.10 | `infra/aws-offsite-backup/README.md` |
| AWS account guardrail | `account-monthly-30usd` budget | Same README |
| Stripe | Per-transaction fees, no infra cost | Payment provider |
| **Total infrastructure** | **Under $50** | Project constraint |

The cheap choices were deliberate: SSE-S3 instead of SSE-KMS (a KMS key adds $1 a month for no extra protection here), an arm64 Lambda at 128 MB, and an S3 native state lock instead of a DynamoDB table.

## 12. Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| Webhook dies mid-booking | Customer has paid, booking not created yet | `booking.creationError` on the payment doc; Vercel logs | Stripe retries; the stale lock is taken over after 5 minutes and existing travellers are reused |
| Gmail API error or quota | No confirmation email | Cloud Logging error from `onReservationPaid` | Staff resend; the next booking step tries again |
| Two buyers for the last sale slot | One buyer loses the slot | Firestore transaction on the inventory doc | The loser is refunded automatically (`SaleConflictError`) |
| Firestore regional outage | App down; rate limiter fails open | Errors in Vercel and Cloud Logging | Wait for Google; restore from S3 only in a disaster |
| Vercel blocks a deploy | New code doesn't ship; prod stays on the last good build | Noticed by hand (twice in Nov 2026) | Redeploy authored by the plan owner; next, upgrade the plan |
| Backup export or S3 copy fails | No fresh backup | Daily Lambda: missing, older than 100 h, failed collections or 0 docs | Force-run in Cloud Scheduler; the alert email needs a subscriber first |
| Firebase app init order on warm instances | Every staff save returns 401 | Staff reports | Look up the default app by name (fixed Nov 2026) |
| A data-fix script writes bad values | Wrong balances on bookings | Staff reports, version history | Re-apply the rollback JSON snapshot |

## 13. Operations runbook

**Deploy.**
1. App: push to `main`; Vercel builds prod. Previews build only for `preview/*` branches or a `[preview]` commit message (`vercel.json`).
2. Functions: `FUNCTIONS_DISCOVERY_TIMEOUT=60 firebase deploy --only functions:<name> --project prod`. The CLI's code loading can time out at 10 s on this codebase.
3. Rules: `npm run test:rules`, then `firebase deploy --only firestore:rules,storage`.
4. AWS: `terraform plan` and `terraform apply` in `infra/aws-offsite-backup`. `allowed_account_ids` refuses any other account.

**Rollback.**
1. App: promote the previous deployment in Vercel.
2. Functions: check out the last good commit and redeploy that function.
3. Data: `npm run migrate:rollback<NNN>`, or re-apply the rollback JSON a fix script wrote.

**Restore.**
1. Download one run's `collections/*.json` from S3 or Storage.
2. Import it into `imheretravels-dev` and compare counts with `_export-summary-*.json`.
3. There is no import script yet; the README plans a quarterly drill. [ASK DAVID: has the first restore drill been run?]

**Rotate a secret.**
1. Stripe webhook secret: roll it in Stripe, update `STRIPE_WEBHOOK_SECRET` in Vercel, redeploy.
2. firebase-admin key: create a new service-account key, update `FIREBASE_PRIVATE_KEY` in Vercel, redeploy, delete the old key.
3. Gmail token: run `setup-oauth2.js`, check scopes with `check-refresh-token-scopes.mjs`, update `functions/.env.imheretravels-a3f81`, redeploy the functions.
4. AWS backup: nothing to rotate. STS credentials last one hour.

**Investigate an incident.**
1. `firebase functions:log`, plus Vercel runtime logs for the route.
2. Read the `stripePayments` doc: `payment.status`, `booking.creationLock`, `booking.creationError`.
3. Query Stripe read-only for the PaymentIntent and its charges.
4. Write it up in `docs/incidents/` with an open/closed table and close-out criteria.

## 14. Numbers I can quote

- About 970 commits, 8 contributors, 124 API route files, 72 test files (repo).
- 27 exported Cloud Functions, all in asia-southeast1; global cap of 10 instances, export capped at 1 (code).
- First off-site run: 12 collections, 6,440 docs, 33.9 MB, 0 failures (backup README, 2026-11-23).
- Backups: Mon/Thu 02:00 Manila, alert past 100 h (max gap is 96 h), 30-day lock, 90-day expiry, about $0–0.10 a month (Terraform).
- STS credentials: 1 hour, refreshed 5 minutes early (`offsite-backup.ts`).
- Monitor Lambda: Python 3.13, arm64, 128 MB, 30 s timeout, daily at 09:00 Manila (Terraform).
- Sale: 15-minute default hold, up to 20 slots, 12 claims per IP and 6 per email per 10 minutes (code, commits).
- Webhook creation lock: abandoned after 5 minutes (code).
- Trigger and export functions: 540 s timeout, 1 GiB (code).

## 15. What I'd do differently

- **CI on day one.** Deploying from laptops, with no test gate, made every release depend on me remembering. Vercel also blocked production deploys twice in November 2026, once on the Hobby plan's commit-author check.
- **Server SDK from the first route.** The early API routes used the browser SDK, so the rules stayed in test mode until November 2026. Locking down later meant a migration across dozens of routes.
- **Verify email before taking money.** The July incident showed the gap. The fix is a one-time code before Stripe, and it hasn't shipped yet.
- **Backups in the client's own AWS account.** Today the bucket sits in my account with the client's approval. I'd also create the dedicated service account and the alert subscription at the first `apply`.
- **Deterministic idempotency keys everywhere.** The reservation intent key includes `Date.now()`, so it only protects against an immediate double call. Reusing an existing intent covers most retries, but the sale path's hold-based key is the better pattern.

## 16. More interview questions

**Q: Have you used CDK?** No. My IaC is Terraform: this stack has an S3 backend with native locking, `allowed_account_ids` and default tags. The ideas map across (constructs to modules, `cdk diff` to `terraform plan`), and since my app code is TypeScript I expect to pick CDK up quickly.

**Q: Why web identity federation instead of an IAM user?** An access key is a long-lived secret that someone has to store and rotate. With federation, STS checks Google's signature and the trust policy, and hands back one-hour credentials.

**Q: What does the trust policy pin?** The audience, plus `azp` and `sub` set to the service account's numeric uniqueId. Pinning only the audience would let any Google service account mint a matching token.

**Q: Compliance or governance mode?** Compliance. Governance can be bypassed with a permission; compliance can't, not even by root. The trade-off is that a bad upload stays for 30 days.

**Q: Why does the monitor have `s3:ListBucket`?** Without it, a missing object returns 403 instead of 404. I wanted the honest "no backup" signal, so I scoped ListBucket to the `latest/` prefix.

**Q: How do you stop two people buying the last slot?** Every hold change runs in a Firestore transaction on the tour's inventory doc, so the claims are serialized. Expiry is lazy, so no cron is needed for correctness.

**Q: Why does the rate limiter fail open?** During a sale, refusing every buyer because a counter is down costs more than a short burst of extra claims. The holds still protect inventory.

**Q: How would you add CI?** GitHub Actions running lint, Vitest, rules tests on the emulator, and `terraform fmt`, `validate` and `plan`. Deploys would use workload identity federation to GCP and OIDC to AWS, the same keyless pattern as the backup.

**Q: How would you prove a restore works?** Import a run into the dev project and compare document counts with the summary file, on a calendar. A backup is only real once a restore has worked.

**Q: What would a fintech auditor flag first?** The long-lived firebase-admin key, plain-env secrets and the missing CI gate. The backup design (immutable, cross-account, monitored) is the part I'd show them.

## 17. Interview cheat sheet

- Vercel + Firebase serverless: no servers, usage-based cost, capped concurrency.
- Default-deny rules; all server writes go through firebase-admin after a role check.
- The Stripe webhook is signature-verified and idempotent.
- Off-site backup: OIDC federation, a write-only role, compliance Object Lock.
- The monitor checks the backup output, not just whether the job ran.

**Q: Why not Firestore's managed backups?** They live in the same project. I wanted a copy that survives the project being deleted or an owner account being compromised.

**Q: How do you avoid duplicate bookings on retries?** The handler checks whether a booking is already linked to that payment before creating one.

**Q: Weakest point?** Delivery and alerting. There's no CI gate, deploys are manual, and backup alerts have no subscriber yet. CI comes next.

## Whiteboard version

Diagram: `prod-architectures.drawio`, page `Imheretravels-Simplified` (9 boxes, about 3 minutes to draw).

### Drawing order

1. Draw a stick figure on the left and label it **Customers + staff**.
2. Draw a **Vercel** cloud outline. Inside it, add **Vercel edge: TLS + CDN** and an arrow **1 HTTPS** from the users.
3. Next to the edge, still inside Vercel, add **Next.js: UI + API routes** and arrow **2**.
4. Draw a **Google Cloud · Firebase (Singapore)** outline. Inside it, add a **Firestore** cylinder (bookings + payments), arrow **5 write** from Next.js, and **Firebase Auth: staff sign-in** underneath.
5. To the right of Firestore, add **Cloud Functions: triggers + cron** and arrow **6 trigger**.
6. On the far right, start the externals column. Put **Stripe** at the top, with arrows **3 intent** (Next.js → Stripe) and **4 webhook** (Stripe → Next.js) along the top. Put **Gmail API** level with Functions, with arrow **7 email**.
7. Bottom right: draw an **AWS · 2nd account** outline with an **S3** cylinder (locked backup) and a **backup** arrow from Functions.
8. Along the bottom, draw one dashed arrow: **GitHub push → Vercel build → prod**, noting that functions are deployed by hand.
9. Add four sticky notes: Cost (top left), Security (under Vercel), Reliability (under Google Cloud), Next at 10× (bottom right).

### 60-second narration

"This is the booking and operations platform for a small-group tour company: a staff back office plus the public reservation form. Customers and staff come in over HTTPS to Vercel's edge (1), which serves a Next.js app (2). The app is both the UI and the API. When a customer pays a deposit, the API creates a Stripe PaymentIntent (3), and the card goes straight to Stripe, so card data never touches my servers. Stripe then calls a signed webhook (4), and the API writes the payment and the booking to Firestore (5). That write triggers a Cloud Function (6), which sends the confirmation through the Gmail API (7). Staff sign in with Firebase Auth, and every staff route checks their role on the server. Twice a week, a function copies the database into a locked S3 bucket in a separate AWS account, with no stored keys. It's all serverless and under fifty dollars a month."

### Likely follow-up questions

**Security: how do you protect the data?** Every staff API route verifies the Firebase ID token and checks role and approval on the server, and the Firestore and Storage rules deny all other client access. The backup uses OIDC federation into a write-only AWS role, so there are no long-lived keys to leak.

**Reliability: what happens if the webhook fails halfway?** Stripe retries it. The handler checks whether a booking is already linked to that payment before creating one, so a retry finishes the job without creating a duplicate. For a disaster, there's an immutable off-site copy that a daily Lambda checks.

**Scale/cost: why serverless, and what breaks first at 10×?** With a small team and under $50 a month, managed serverless means nothing to patch and cost follows usage. The first thing to break is email: sends go through Gmail with no retry queue, so I'd move them to Cloud Tasks and a transactional email provider.

### What I left out on purpose

Cloud Storage, Cloud Scheduler, the www marketing site (its sale page calls the hold API in this app), the Lambda monitor and its alerts (EventBridge, SNS, CloudWatch), the STS writer role, other Google APIs (People, Sheets, Business Profile, TourRadar, Tag Manager), the dev project, Cloud Logging, where secrets are stored, Terraform, and the local tests.
