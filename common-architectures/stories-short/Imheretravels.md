# ImHereTravels: Architecture Story

> **Last updated:** 2026-11-25 · **Status:** current · Diagram: `prod-architectures.drawio`, page `Imheretravels`

## 1. What I built and for whom

ImHereTravels runs small-group tours, mostly for customers in the UK and Ireland. I built the platform the business runs on: a staff back office (bookings, tours, payment plans, enquiries, email automation) and the public form where customers pay a deposit. It replaced spreadsheets and Apps Script. I led a core team of two to three developers and owned the architecture. Work started in August 2025, and the repo now has about 970 commits from 8 contributors in total. The constraints:
- **Budget:** infrastructure under $50 a month.
- **Compliance:** PII and passport data fall under UK GDPR, and payments had to keep card data out of our PCI scope.
- **Deadline:** slot holds and rate limits had to be live before the Black Friday Sale 2026 opened.

## 2. Architecture in one paragraph

A Next.js 16 app on Vercel (`admin.imheretravels.com`) serves the staff UI, the public form and about 120 API routes. Firebase is the backend: Auth, Firestore and Storage. Cloud Functions (2nd gen, Singapore) react to Firestore changes and run the scheduled jobs. For a deposit, the API creates a Stripe PaymentIntent and the card goes straight to Stripe. A signed webhook then writes the payment and the booking, and a Firestore trigger emails the confirmation through the Gmail API. Twice a week, a function exports the database to Storage and to a locked S3 bucket in a separate AWS account. A daily Lambda checks each run.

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

## 7. What I'd do at 10× scale

- GitHub Actions running unit and rules tests, deploying through workload identity federation.
- Cloud Tasks for retried, idempotent email sends, and a transactional email provider instead of Gmail's daily quota.
- Uptime and error alerting.
- Vercel's region pinned next to Firestore.
- Firestore point-in-time recovery.

## 8. Interview cheat sheet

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

Cloud Storage, Cloud Scheduler, the www marketing site and its sale-hold API, the Lambda monitor and its alerts (EventBridge, SNS, CloudWatch), the STS writer role, other Google APIs (People, Sheets, Business Profile, TourRadar, Tag Manager), the dev project, Cloud Logging, where secrets are stored, Terraform, and the local tests.

