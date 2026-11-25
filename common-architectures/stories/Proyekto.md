# Proyekto: Architecture Story

> **Last updated:** 2026-11-25 · **Status:** current · Diagram: `prod-architectures.drawio`, page `Proyekto`

## 1. What I built and for whom

Proyekto is a managed work-delivery platform. Clients fund digital projects, vetted consultants lead them and talent executes, using shared roadmaps, chat, time sheets, meetings, contracts and an AI assistant that edits roadmaps. It runs on the web, Android and iOS. A team of two to three built it, starting in December 2025; by November 2026 it had about 1,800 commits across six units. It is in pre-launch beta with invited users. The main constraint is infrastructure spend under $50 a month, so everything is on-demand: the database runs on Supabase's Free plan, all compute scales to zero, and there is no formal compliance scope yet.

## 2. Architecture in one paragraph

Cloudflare serves the React SPA from Workers static assets and proxies `api.proyekto.tech` to a NestJS API on Cloud Run in Singapore. The API owns every write to Supabase Postgres in the same region and uses Upstash Redis for rate limits and caching. The browser calls a Python AI agent on Cloud Run directly, and the agent calls OpenAI, then commits edits back through the API as the user. The backend publishes events to a Cloudflare Worker whose Durable Objects fan them out over WebSockets. Files live in R2. Untrusted PDFs go through Cloud Tasks to an isolated Cloud Run worker, and Cloud Scheduler runs the crons. Each unit deploys from its own GitHub Actions workflow.

### Diagram (simplified)

Numbers match the arrows on the `Proyekto-Simplified` page and the 60-second narration below.

```text
 [Users: web + mobile]
     | 1 HTTPS                    ^ 8 WSS                       4 HTTPS (direct to agent)
     v                            |                                      |
 +--------------------------- Cloudflare ----------------------------+   |
 | [Edge: DNS, TLS, SPA, proxy]   [Workers + Durable Objects]  [R2]  |   |
 +-------------------------------------------------------------------+   |
     | 2 HTTPS + secret origin header   ^ 7 publish                      |
     v                                  |                                v
 +------------------- Google Cloud Run (Singapore) -------------------------+
 | [NestJS API] ---------------------------+   <--6 commit as user--  [Python AI agent]
 +-----|--------------|-------------------------------------------------|---+
       | 3 SQL        | cache                                           | 5 LLM
       v              v                                                 v
 [Supabase Postgres] [Upstash Redis]                                [OpenAI]

 CI/CD: GitHub --> Actions (Workload Identity Federation) --> Artifact Registry --> Cloud Run
        . wrangler --> Cloudflare
```

## 3. Request lifecycle

I trace a signed-in user editing a roadmap task, because it touches every layer.

1. **DNS and TLS.** `api.proyekto.tech` is a proxied Cloudflare record, so TLS ends at Cloudflare's edge. Cache rules only cache public GETs, so a write passes through.
2. **Edge rules.** A transform rule sets `X-Origin-Verify` to the secret, overwriting any value a client sent. A config rule sets origin TLS to `full` toward the Cloud Run domain mapping (`ghs.googlehosted.com`).
3. **Compute.** Google's front end routes to `proyekto-backend`. With zero minimum instances, the first request may wait for a cold start, which CPU boost shortens. Each instance takes 20 concurrent requests.
4. **Middleware and guards, in order.**
   - The origin-verify middleware compares SHA-256 digests in constant time, then deletes the header so no log sees it.
   - `SupabaseAuthGuard` verifies the JWT locally. JWKS fetches time out after 1.5 s and fall back to GoTrue. A Redis deny-list blocks deleted users, with a 60 s in-process negative cache.
   - `GlobalRateLimitInterceptor` runs one pipelined `INCR`+`EXPIRE` on Upstash and fails open after 250 ms.
   - Per-route `@Throttle` limits apply to expensive actions.
   - A request timeout of 25 s applies, or 120 s for a short list of long-running paths.
5. **Authorization and data.** The service resolves the caller's role from `project_access` once per request, then writes to Postgres through the service-role client. Every Supabase call has a 12 s bound. Reads get a 6 s first attempt and one retry. Writes are never retried, because they are not safe to repeat.
6. **Fan-out.** The service publishes `data_changed` to the realtime Worker with a shared token. It is fire-and-forget and never throws. The Durable Object for `roadmap:{id}` broadcasts to every socket, and each browser invalidates its React Query cache and refetches.

The AI path has its own budget. The web client waits up to 180 s. The agent stops starting new model turns after 90 s and ends a step by 165 s, under Cloud Run's 300 s. OpenAI calls time out at 90 s and agent-to-API calls at 20 s. A commit retries once on `STALE_REVISION` with the same idempotency key, and once after 1 s on 5xx, 408 or 429.

## 4. Data and storage

| Store | What lives there | Notes |
|---|---|---|
| Supabase Postgres 15 (Singapore) | All business data: profiles, workspaces, projects, roadmaps, chat, time entries, contracts, invoices | 456 migrations from Dec 2025 to Nov 2026 are the source of truth |
| Upstash Redis | Rate-limit counters, cache-aside data, agent sessions, traces, run locks, idempotency records, revoked-user list | Everything has a TTL |
| R2 `proyekto-media` | Public assets (avatars, banners, attachments) | Served from `cdn.proyekto.tech` |
| R2 `proyekto-private` | Identity documents, payout proofs, invoice PDFs | Bare keys; read only through presigned GETs |
| Durable Objects | Live WebSocket connections per room | Hibernate when idle |

**Tenancy.** It is one shared schema. Access comes from `project_access`, with exactly one row per project and user and a role ladder of owner > admin > editor > commenter > viewer. Workspace membership never grants project access. That rule keeps billing seats and data access separate.

**RLS.** RLS is enabled on nearly every table (227 `ENABLE ROW LEVEL SECURITY` statements across 114 migrations). Hard invariants live in `SECURITY DEFINER` functions and triggers. For example, contract parties are locked once a contract is signed.

**Retention.** Agent sessions live in Redis for 4 h and traces for 15 min. A durable memory snapshot is kept in `roadmap_ai_sessions.metadata.agent_state`. `roadmap_change_history` stores operations and semantic diffs, never full snapshots. The undo timeline expires after 30 days. Terminal invoices and contracts survive project deletion and keep snapshots of the parties.

**Migrations and backups.** Production migrations go through the Supabase MCP `apply_migration` path, and local `db push` to production is not allowed. A dev-sync script copies the production schema to dev and refuses to change any other project. It never copies production rows. Backups are the manual `pg_dump`s, since the Free plan has no PITR.

## 5. Key decisions and trade-offs

**On-demand serverless.** I needed an API and an agent that cost nothing while beta traffic is idle. The options were VMs, GKE and Cloud Run; I chose Cloud Run with zero minimum instances and capped maximums (20 backend, 3 agent instances), so spend tracks usage and nothing needs patching. The costs were cold starts (softened by CPU boost), Cloud Scheduler for crons, and request timeouts. Long AI runs became client-driven steps (90 s soft, 165 s hard) that stay under the web's 180 s timeout.

**Cloudflare for the edge.** Hosting (Vercel), realtime (Supabase Realtime) and storage (Supabase Storage) were spread across vendors. I moved them to Workers, Durable Objects and R2 for one edge vendor, per-room state and no egress fees. The cost was running two clouds and adding an origin lock.

**Security before scale.** With little budget, I put the free layers in first: Cloudflare's proxy, a secret origin header and an app-level rate limiter. A load balancer with Cloud Armor is written in Terraform but not applied. At about $33 a month it is the first thing the budget goes to, and it is held back only by cost, not design.

**Authorize in code, one region.** Pure RLS policies caused infinite recursion, so the backend authorizes with the service role and RLS remains as defense-in-depth. I moved compute to Singapore, next to the database. Cloud Run spreads instances across zones, but a regional outage would still take the app down.

**Rate limit after auth.** I made the global limiter an interceptor, not a guard. Guards run before auth, so a guard would see only the IP. Every agent call (from Cloud Run's shared egress) and every Claude MCP user (from Anthropic's IPs) would then share one bucket.

## 6. Security

Supabase JWTs are verified locally, and guests and MCP clients (PATs, OAuth 2.1) have their own paths. Authorization uses a per-project role ladder and capability checks. Secrets live in Secret Manager and as Wrangler secrets. CI is keyless through Workload Identity Federation, and every workload has its own service account. The PDF worker has no project roles and only five secrets. There is no VPC: Cloudflare adds a secret `X-Origin-Verify` header, and the API returns 403 without it. A global rate limit runs after auth (600/min per user, 300/min per anonymous IP), with TLS on every hop and provider-default encryption at rest. Next come Cloud Armor, alerting and asymmetric JWT keys.

## 7. Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| Leaked cloud credentials from CI | No service-account keys. GitHub OIDC goes through WIF, which trusts only the `Prodigitality/proyekto` repo on `main`. Separate deployer and runtime service accounts, and the deployer cannot read secrets | Cloudflare deploys still use a long-lived API token. Actions are pinned to major tags, not SHAs |
| Bypassing the edge | `X-Origin-Verify` enforced since 2026-11-23. The app refuses to boot in `report` or `enforce` mode without a secret of at least 32 characters | Ingress is still `all`, so blocked requests still wake Cloud Run. Next: the LB + Cloud Armor and LB-only ingress |
| Stolen or stale access tokens | 1 h JWT expiry, local verification, and a deleted-user deny-list (at most 60 s of exposure per instance) | Supabase tokens use a shared HS256 secret. Next: asymmetric keys |
| Data exposure through PostgREST and the anon key | RLS on nearly all tables. Client writes are revoked on invites, membership and roadmap tables (Sept 2026). The backend is the only writer | One roadmap SQL predicate is slightly wider than the backend check, and a profile route leaked private fields until I fixed it in Nov 2026 |
| Abuse and runaway cost | Global and per-route limits (for example 5 workspace creations per hour, 10 PDF conversions per minute), max instances 20/3/3, and agent caps of 8 steps and 24 tool calls | The limiter fails open while Redis is down, and there are no billing alerts yet |
| Hostile file upload | PDFs are parsed in a separate worker: its own SA, five secrets, an R2 token scoped to the private bucket, concurrency 1, 60 s timeout, invoked only by Cloud Tasks with OIDC | A parser exploit can still read the private bucket and the service-role key |
| Supply chain | `npm ci` from a lockfile, a two-stage image running as `USER node`, Wrangler pinned to 3.114.17 | No Dependabot or image scanning, and deploy workflows don't run the test suites |
| Third-party AI clients (MCP) | PATs stored as SHA-256 hashes. Writes need a `*:write` scope plus live permission, and write scopes are unchecked by default on OAuth consent | OAuth tokens are stateless, so revoking one relies on expiry and the deny-list |

## 8. Reliability and operations

Every deploy ends with a health check, and a revision that fails to boot never takes traffic. Rollback means shifting traffic to an earlier revision, and `edge-rollback.sh` reverses the edge changes in a safe order. Logs go to Cloud Logging and traces to Cloud Trace via OpenTelemetry (10% sampling), but no alerts exist yet. The Free plan has no point-in-time recovery, so I take manual `pg_dump` backups, and migrations can rebuild the schema. When parts fail:

- the rate limiter fails open after 250 ms;
- realtime is fire-and-forget and AI traces still poll;
- PDF crashes stay inside the worker;
- invoice crons are idempotent.

## 9. Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| Upstash Redis | The API keeps working without limits or cache. AI sessions return 503 `SESSION_STORE_UNAVAILABLE` (retryable) | `cache_outcome status=ERROR` in logs | Automatic when Redis returns. Sessions rehydrate from the Postgres snapshot |
| Supabase Postgres | App down. It is the single point of failure | User reports and 5xx in logs. The health check (`GET /`) does not touch the DB | Supabase restores the service. Worst case, restore a manual dump into a new project |
| Gmail refresh token revoked | All email stops. OTPs fail loudly, while invites and invoices fail silently | Happened 2026-10-15; found 8 days later from a user's failed password reset | Mint a new token, add a Secret Manager version, roll a new revision. The outbox lost nothing |
| Bad backend build | None if it fails to boot, because the old revision keeps serving | The deploy smoke test fails the run | Shift traffic back to the previous revision |
| Origin secret mismatch | Every API call returns 403 | Smoke test, or `curl` against the API | Set mode to `report`, re-apply `infra/cloudflare` with the current secret, redeploy |
| Hostile or broken PDF | Only that upload stalls | Worker logs | The 10-minute sweep retries it or rejects it |
| Slow OpenAI or long agent run | The step returns `continue`, and the web keeps going | Trace events | Run lock TTL is 300 s, so a crashed run frees itself |
| Realtime Worker | No live updates | Clients stop receiving pushes | Data is still correct on refetch, and AI traces poll |

## 10. Operations runbook

**Deploy.** Push to `main` under `backend/**`. The workflow authenticates through WIF, builds `backend:<git sha>`, pushes it to Artifact Registry, and deploys the PDF worker and then the backend. It then curls `GET /` up to five times for `"status":"ok"`. When an agent change depends on a backend change, I deploy in this order: backend, then agent, then web.

**Rollback.** `gcloud run services update-traffic proyekto-backend --region=asia-southeast1 --to-revisions=<REV>=100`. For the edge, `infra/scripts/edge-rollback.sh status` shows the current state, and `edge-rollback.sh all` undoes the backend first, then Cloudflare, then the LB. After a pin, `--to-latest` resumes normal deploys.

**Restore.** Restore the latest manual dump into a fresh Supabase project in Singapore. Replay `supabase/migrations/` if only the schema is needed. Point the `SUPABASE_*` secrets at the new project and redeploy. [ASK DAVID: where the dumps are stored and how often they are taken]

**Rotate a secret.** Add a new Secret Manager version. Deploys mount `:latest`, which resolves when a revision starts, so a redeploy picks it up. For the origin secret, switch to `report`, re-apply `infra/cloudflare` with the new value, redeploy, then switch back to `enforce`. Gmail tokens are minted with `scripts/gmail_auth.mjs`.

**Investigate.** Check `curl -sI https://api.proyekto.tech/` for `server: cloudflare` and a `cf-ray`. In Cloud Logging, search for `origin-verify`, `cache_outcome`, `edge_purge` and `event=roadmap_ai_commit_*`. Follow agent runs by their `X-Trace-Id`, and slow calls in Cloud Trace.

## 11. Cost breakdown

| Component | Monthly | Source |
|---|---|---|
| Supabase Postgres + Auth | $0 (Free plan) | Story |
| Cloudflare proxy, DNS and rules | $0 (Free plan) | `edge-security.md` |
| Upstash commands for the global rate limit | ~$0.65 | `edge-security.md` |
| Cloud Run, Upstash base, Workers/DO, R2, OpenAI | [ASK DAVID: actual split] | |
| **Total today** | **under $50** | Story |
| LB forwarding rule (planned) | $18.25 | `edge-security.md` |
| Cloud Armor policy + 9 rules (planned) | $14 | `edge-security.md` |
| LB requests and data processing (planned) | < $0.50 | `edge-security.md` |

## 12. How I approached problems

**Phantom STALE_REVISION.** AI commits failed even when nobody else had edited the roadmap. I traced it to an authorization cache that kept the whole row, which froze `updated_at` for the cache TTL. I changed it to cache only the verdict and re-read the row (`4c78a4a6`).

**Origin lock rollout.** I ran the check in report mode until browsers, Cloud Scheduler and the realtime Worker all sent the header, and only then enforced it. Cloudflare rejected the first secret because it had a trailing CR from Windows. I rotated the secret and trimmed it in both stacks (`0ea85e1b`).

**Password reset takeover.** An email lookup fell back to a GoTrue admin call that ignores the email filter and returns the first page of users. A reset for an address with no profile row could then bind to another user. I replaced it with an exact service-role RPC that fails closed and added a DB trigger that rejects mismatched rows. One mis-linked row existed in production, and it expired unused (`38fb2498`).

## 13. Numbers I can quote

- Under $50/month for the whole platform; the Cloud Armor edge is about $33/month more (story, `edge-security.md`).
- 1,831 commits and 456 migrations, Dec 2025 to Nov 2026 (git log, `schema-overview.md`).
- 89 accounts in production on 2026-10-02 (commit `38fb2498`).
- Rate limits: 600/min per user and 300/min per anonymous IP. The limiter fails open after 250 ms and costs two Redis commands per request (`edge-security.md`).
- Cloud Run: backend 1 vCPU/1 GiB, 20 concurrent requests, max 20; agent max 3, concurrency 10; PDF worker 2 GiB, concurrency 1, 60 s, max 3 (workflows).
- The AI applies a batch of up to 90 operations at once on the open roadmap. In workspace scope, more than 15 operations or any delete needs confirmation (agent config).
- Explicit prompt caching gave 56% cached input on a five-turn session (agent docs, 2026-09-16).

## 14. How it scales from here

1. **At launch:** apply the ALB and Cloud Armor stack, which adds Cloudflare-only allowlisting, per-client edge throttling and OWASP rules. Then close Cloud Run ingress to the load balancer only.
2. **First paying customers:** move to a paid Supabase tier with daily backups and PITR, replacing the manual dumps, and add SLO alerts.
3. **About 10× beta load:** keep one warm backend instance, add a read replica, and queue long agent runs instead of using client-driven steps.
4. **Later:** consider a second region once cost and data residency justify it.

## 15. What I'd do differently

- **Alerts before features.** Our email was down for 8 days before a user noticed. One log-based alert on failed sends would have caught it in minutes.
- **Lock down grants from day one.** Supabase's default grants gave `authenticated` full DML. Policies that never pinned their columns stayed open until I closed them in September 2026.
- **Gate deploys on tests.** The workflows run the build and type checks but not the unit tests. A broken lockfile reached `main` several times and failed the deploy.
- **Remote Terraform state.** The edge stacks keep local state because it holds the origin secret. A locked remote backend with the secret kept out of state would be safer for a team.
- **Asymmetric JWTs earlier.** Supabase tokens are HS256, so the same secret is copied into the backend and the realtime Worker. The verifier already accepts ES256/RS256 through JWKS.

## 16. Interview cheat sheet

- A team of two to three runs six independently deployed units for under $50 a month, all on-demand.
- Keyless CI through GitHub OIDC and Workload Identity Federation.
- The API is origin-locked to Cloudflare, rolled out report-first.
- Untrusted file parsing is isolated by identity and secrets.
- Cloud Armor is built and costed, and comes first when budget allows.

**Q: Why no VPC?** Cloud Run is fully managed and every dependency is TLS SaaS. Ingress, IAM and the origin lock form the boundary.

**Q: What if Redis dies?** Rate limits fail open and the API keeps serving from Postgres. The AI assistant returns a retryable 503 until Redis is back, then sessions rehydrate from Postgres snapshots.

**Q: Biggest risk?** Restoring from a manual dump instead of PITR, and no alerting. Both are fixed in stage 2.

### More interview questions

**Q: How would this map to AWS?** Cloud Run becomes ECS Fargate or App Runner. Cloud Tasks and Scheduler become SQS and EventBridge Scheduler, Secret Manager becomes Secrets Manager, and Supabase becomes RDS or Aurora Postgres. Cloudflare's edge becomes CloudFront with WAF, and the origin header works the same way.

**Q: How does keyless CI work?** GitHub mints an OIDC token, and Google's WIF swaps it for short-lived credentials only if the repo is `Prodigitality/proyekto` on `main`. On AWS this is an IAM role trusting `token.actions.githubusercontent.com` with a `sub` condition.

**Q: Have you used CDK?** No. My IaC is Terraform: the Cloudflare edge, the GCP load balancer with Cloud Armor, and Supabase settings. I'd expect the same habits to carry over, such as `cdk diff` before deploy, small stacks and drift checks. CloudFormation-managed state would also fix my local-state problem.

**Q: How do you rotate a secret without downtime?** I add a new version and roll a new revision, since `:latest` is read at start. For the origin secret, I switch to `report` mode first so a mismatch is logged, not blocked.

**Q: Why is the rate limiter fail-open?** An Upstash outage shouldn't take the product down. The edge and max-instance caps still bound the damage, and Cloud Armor will add an edge throttle that does not depend on Redis.

**Q: How do you stop the AI from corrupting data?** The agent has no DB access. It commits through the API as the user, with a revision token for optimistic concurrency and an idempotency key scoped to user and operations hash. Large or cross-roadmap batches wait for confirmation.

**Q: How do you keep cost from running away?** Max instances cap compute. The agent has turn, tool-call and step caps, and expensive routes have their own throttles. What's missing is a billing alert.

**Q: How do you deploy schema changes safely?** Migrations are files in the repo. I apply them to dev first, then to production through the audited MCP path. A DB guard can ship ahead of the code that relies on it.

**Q: What would you monitor first?** 5xx rate and p95 latency on the API, failed email sends, Redis errors and OpenAI spend.

**Q: Why not put the PDF parser in the API?** A hostile PDF could crash or own the process holding every secret. The worker is single-request, short-lived and least-privileged.

## Whiteboard version

Diagram: page `Proyekto-Simplified` in `prod-architectures.drawio`, with 10 boxes, 8 numbered arrows and 5 security badges.

### Drawing order

1. **Users:** a stick figure on the left, labelled "web + mobile".
2. **Edge:** a Cloudflare outline holding three shapes:
   - "Cloudflare edge: DNS · TLS · SPA · proxy"
   - "Workers + Durable Objects: realtime"
   - an R2 cylinder below them
   - Then draw arrow **1 HTTPS** from the users to the edge box.
3. **Compute:** a Google Cloud outline with two Cloud Run boxes, "NestJS API" at the top and "AI agent" at the bottom. Arrow **2 HTTPS** goes from the edge to the API.
4. **Data:** two cylinders on the right, Supabase Postgres (arrow **3 SQL**) and Upstash Redis (arrow "cache").
5. **Agent path:** arrow **4 HTTPS** from the users along the bottom to the agent, then **6 commit** from the agent up to the API.
6. **Externals:** one column on the far right.
   - OpenAI: arrow **5 LLM** from the agent.
   - Gmail · Calendar · FCM: arrow "notify" from the API.
7. **Realtime loop:** **7 publish** from the API to the Worker, **8 WSS** from the Worker back to the users, and "upload" from the Worker to R2.
8. **CI/CD:** one dashed arrow along the bottom labelled "GitHub → Actions (OIDC) → Artifact Registry → Cloud Run · wrangler → Cloudflare".
9. **Security layers:** a red dashed box around the API (the trust boundary), then red badges: **S1** Cloudflare adds a secret header, **S2** API checks header, JWT, rate limit and roles, **S3** RLS backstop, **S4** agent acts as the user, **S5** keyless OIDC deploys.
10. **Annotations:** four sticky notes, for Security, Cost/scale, Reliability and Next at 10×.

### 60-second narration

> "Proyekto is a managed delivery platform. Clients fund projects, vetted consultants lead them, and talent delivers, with an AI assistant that edits the project roadmap. Users come in on the web or the mobile app.
>
> **One:** everything hits Cloudflare first. That's DNS, TLS, the React app served from Workers, and a proxy for the API.
>
> **Two:** the proxy forwards API calls to a NestJS service on Cloud Run in Singapore. The API refuses anything that didn't come through Cloudflare.
>
> **Three:** the API owns every write to Supabase Postgres in the same region, and uses Upstash Redis for rate limits and caching.
>
> **Four:** for AI, the browser talks straight to a Python agent on Cloud Run. **Five:** the agent calls OpenAI. **Six:** it commits roadmap edits back through the API as that user, so the same permission checks apply.
>
> **Seven:** when data changes, the API publishes to a Cloudflare Worker. **Eight:** Durable Objects push the change to every open browser over WebSockets. Files live in R2.
>
> Deploys run on GitHub Actions with OIDC, so there are no stored cloud keys. Everything scales to zero, which keeps the beta under fifty dollars a month."

### Likely follow-up questions

- **Security: "What stops someone calling Cloud Run directly?"** A Cloudflare transform rule adds a secret header. The API compares it in constant time and returns 403 without it. I ran it in report-only mode until every caller sent the header, then enforced it. A per-user rate limit after auth sits behind that.
- **Reliability: "What if Redis or the database goes down?"**
  - **Redis:** the rate limiter fails open after 250 ms, so API requests degrade instead of failing. The AI assistant returns a retryable error until Redis is back, then sessions rehydrate from snapshots in Postgres.
  - **Postgres:** it's the single point of failure. It's managed by Supabase, but on the Free plan there's no point-in-time recovery, so I take manual `pg_dump` backups. PITR is the first upgrade once there's revenue.
- **Scale/cost: "What breaks first at 10×?"** Cold starts and the Free-plan database. I'd keep one warm API instance, move to a paid database tier with PITR and a read replica, and apply the load balancer + Cloud Armor stack that's already in Terraform (about $33 a month).

### Left out on purpose

These are all on the detailed page:
- PDF worker behind Cloud Tasks, with its own service account
- Cloud Scheduler crons
- Secret Manager and the per-service IAM accounts
- Cloud Logging and Cloud Trace
- Artifact Registry
- Cache, redirect and origin rules
- Mobile OTA and store pipelines
- MCP server
- Stripe (test mode)
- Planned docrender service
- Terraform
