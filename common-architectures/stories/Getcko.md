# Getcko: architecture story

_Last updated: 2026-11-25. Diagram: page `Getcko` in `prod-architectures.drawio`._

## 1. What I built and for whom

Getcko is a multi-tenant B2B platform. Businesses configure an AI agent, publish their knowledge and embed a website widget. The widget gives visitors cited answers and page actions they approve. I led the build and infrastructure on a small team. The constraints: pre-launch with no users yet, about $30/month of AWS spend, no deadline and no compliance scope.

## 2. Architecture in one paragraph

A Next.js dashboard with Better Auth runs on Vercel (`pdx1`). It proxies API calls with a 60-second JWT to one Graviton EC2 `t4g.small` in `us-west-2`. On that instance, Docker Compose runs Caddy (automatic HTTPS), the FastAPI API, a queue worker and PostgreSQL 18 with pgvector. Data sits on encrypted EBS and is dumped nightly to versioned S3. The API and worker call OpenAI and Anthropic. Cloudflare serves DNS, Resend sends email, SSM holds secrets and CloudWatch handles monitoring. GitHub Actions deploys through OIDC and SSM, and Terraform defines everything.

### Diagram (simplified)

Numbers match the arrows on the `Getcko-Simplified` page and the 60-second narration below.

```text
 [Members] --1 HTTPS--> [Vercel: Next.js dashboard + sign-in]
                                 | 2 HTTPS, 60 s JWT
 [Site visitors] --5 widget--+   v
                             v
                 +------ AWS us-west-2, single AZ ------+
                 | EC2 t4g.small, Docker Compose        |
                 |  [Caddy: TLS] --> [FastAPI API]      |--4 HTTPS--> [OpenAI / Anthropic]
                 |                   [queue worker]     |
                 |              | 3 SQL                 |
                 |              v                       |
                 |  [Postgres 18 + pgvector]            |
                 |   data . jobs . vectors . forced RLS |
                 +--------------------------------------+
                                 | nightly pg_dump
                                 v
                 [S3: versioned, encrypted backups]

 DNS: Cloudflare . Email: Resend
 CI/CD: GitHub --> Actions (OIDC, main only) --> ECR :sha --> SSM document (tag only) --> /api/health
```

## 3. Request lifecycle

One dashboard call, such as "list my knowledge sources", traced hop by hop.

1. **DNS and TLS to Vercel.** Cloudflare resolves the dashboard domain to Vercel, which terminates TLS. The function runs in `pdx1` (Oregon), pinned in `frontend/vercel.json`, close to the database in `us-west-2`.
2. **Proxy checks.** The catch-all route `/api/v1/[...path]` forwards only allowlisted business paths. Mutations need the exact dashboard `Origin`. Bodies are capped at 1 MB, or 20 MB for document uploads. The cap is enforced while the body streams, not only from `Content-Length`.
3. **Token.** The proxy hashes the session cookie and looks for a cached access token. It reuses one only while more than 20 seconds of its 60-second life remain. On a miss, it checks the session in Postgres (TLS with `verify-full`, as the `getcko_auth` role) and signs a new ES256 JWT. It never forwards the browser's own `Authorization` header.
4. **Edge to AWS.** The proxy calls the fixed API URL with a 30-second timeout and `redirect: "error"`. The Cloudflare record is DNS-only (grey cloud) and points at the Elastic IP. The security group admits 443. Caddy terminates TLS with its Let's Encrypt certificate and proxies to the API container at `172.28.0.10:3187`. Uvicorn trusts forwarded client addresses only from Caddy's fixed IP.
5. **Verify.** FastAPI fetches the JWKS from the dashboard with a 5-second timeout and caches the key set for 60 seconds. It requires ES256, issuer, audience, `exp`, `iat` and `sub`, and rejects tokens that live longer than 120 seconds. If the JWKS can't be fetched, it returns 503, not 401, so a slow dashboard never signs anyone out.
6. **Authorize and query.** One transaction syncs the user, loads membership, sets the tenant context (transaction-local) and checks the role. Another organization's ID returns 404. SQL runs as `getcko_app` under forced RLS.
7. **Return.** Responses carry `no-store` and `nosniff`. On a 401, the proxy drops its cached token.

**Model calls run in the background.** A widget task creates one durable execution (keyed by an idempotency key) and a job row. The worker claims the job with a 3-minute lease, reserves usage, then calls the provider. Provider HTTP calls time out after 60 seconds. Only connection failures are retried, three attempts with 0.5 s and 1 s backoff, because nothing reached the provider and a retry can't bill twice. The whole planning call is capped at 120 seconds.

## 4. Data and storage

| Data | Where | Notes |
|---|---|---|
| Identity: users, sessions, accounts, verification, JWKS | Postgres schema `auth` (Better Auth) | Sessions last 7 days; reset and verification links 1 hour |
| Organizations, members, agents, provider connections, budgets, usage, audit | Postgres schema `app` | `org_id` on every tenant table, forced RLS, composite tenant foreign keys; audit is append-only at runtime |
| Knowledge chunks and vectors | `app.knowledge_chunks`, `vector(384)` | Encoded on the server with FastEmbed; keyword ranking uses Postgres full-text search |
| Jobs | `knowledge_ingestion_jobs`, `pilot_jobs` | Lease token plus expiry; claimed with `FOR UPDATE SKIP LOCKED` |
| Visitor state | `pilot_sessions`, `pilot_user_usage` | Session tokens stored hashed; visitors stored only as a peppered keyed hash |
| Uploaded files | `/data/knowledge` on EBS, synced to S3 `knowledge/` nightly | Old S3 versions kept 30 days |
| Embedding model cache | `/data/embeddings` on EBS | Downloaded once, then local |
| Secrets | SSM Parameter Store (SecureString) | Eight DB role passwords, the credential key, the OpenAI key, the model catalog |
| Container logs | CloudWatch Logs `/getcko/prod/containers` | 30 days |
| Images | ECR | Last 10 kept, scanned on push |

Money is stored as integer micro-USD (1 USD = 1,000,000). Knowledge versions are immutable. Publishing names one active version, and swapping an index is atomic, so a failed re-index leaves the old one serving.

The data volume (gp3, 20 GiB, encrypted) is separate from the root volume and has `prevent_destroy`, so I can replace the instance and keep the data. At 03:00 UTC a systemd timer runs `pg_dump -Fc` to `s3://…/backups/`. Dumps expire after 30 days, and non-current versions after 7. The bucket blocks public access, enforces bucket-owner ownership, encrypts with SSE-S3 and denies non-TLS requests. A customer-data retention and deletion schedule is still an open decision in the security doc.

## 5. Key decisions and trade-offs

**One instance, not ECS + RDS.** An ALB, NAT gateway or RDS instance costs money monthly before any traffic. On $30 with no users, I chose one `t4g.small` with per-container memory limits. _Cost:_ a single point of failure; I own patching and backups.

**PostgreSQL for everything.** Rather than adding SQS/Redis and a vector database, one Postgres holds data, jobs, search and vectors. Leases, approvals and usage reservations commit atomically under row-level security. _Cost:_ queue throughput is bounded by one database.

**Vercel for the dashboard.** Next.js and Better Auth need a server runtime, and Vercel needs no ops. _Cost:_ Vercel has no fixed IPs, so Postgres faces the internet. ADR 0009 (proposed) moves sign-in into FastAPI to close that.

**Keyless, commandless deploys.** Instead of SSH with a stored key, GitHub assumes an OIDC role trusted only for `main`, and SSM runs a document that accepts only an image tag. _Cost:_ no blue/green; releases restart briefly.

**Single AZ.** EBS lives in one AZ; multi-AZ needs a replica. I rely on auto-recover and nightly backups. _Cost:_ up to a day of data loss if the volume dies.

## 6. Security

- **Auth:** HttpOnly sessions, email verification, 12-character minimum passwords; FastAPI verifies the JWT, then membership, per request.
- **Tenancy:** forced RLS, tenant foreign keys, one database role per job. The app and public roles can't bypass RLS. The dispatcher role bypasses it only to claim job metadata, and the work then runs under the app role.
- **Visitors:** origin-bound tokens, HMAC-signed identity; pay, delete and send are never automated.
- **Secrets and encryption:** SSM SecureString rendered to mode-600 files at deploy; provider keys AES-256-GCM; encrypted EBS and S3, TLS required.
- **IAM and network:** roles scoped to their own resources; Session Manager instead of SSH; IMDSv2; only 80, 443, 5432 open.
- **Abuse:** usage reserved before every model call; daily limits per signed visitor.
- **Next:** close 5432, add rate limits on sign-in and the API, encrypted remote Terraform state, a rehearsed restore.

## 7. Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| Stolen CI credentials deploy bad code | No AWS keys in GitHub. The OIDC role trusts one immutable subject (owner and repo IDs) on `main`. The SSM document accepts a tag matching `^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$`, never a command | Anyone who can push to `main` can deploy. `VERCEL_TOKEN` and the auth migration URL are GitHub secrets. Environments with approvals need a paid plan |
| Attack on public Postgres (5432) | `pg_hba` admits only the two auth roles remotely, `hostssl` with SCRAM and 32-character generated passwords. Clients use `verify-full` | Brute force or a Postgres CVE. ADR 0009 closes the port |
| Cross-tenant data leak | App filters, forced RLS and composite tenant foreign keys. The runtime refuses owner, superuser and BYPASSRLS roles | Policy bugs. Dispatcher and operator roles do bypass RLS, so I keep them narrow |
| Secrets leak from host or state | SSM SecureString, never in user data. Env files written with `umask 077`. IMDSv2 with hop limit 2. Provider keys AES-256-GCM | Local Terraform state holds generated passwords. The encryption key lives on the same host as the data |
| Abuse and runaway model cost | Origin-bound visitor tokens. 10 new sessions per 10 minutes per IP hash or signed visitor. Daily runs per visitor (default 50). Usage reserved before IO. $30 budget alert | No sign-in rate limits of my own and no WAF. The budget reports nothing until the `project` cost tag is activated |
| Prompt injection from documents or pages | Server-side tool allowlist, risk tiers, critical controls never claimable, exact expiring approvals | Model judgment errors. Every benchmark injection task passed, but the agent once picked one of two "Alex" records instead of asking |
| Supply chain | Frozen lockfiles (`pnpm`, `uv --frozen`). Pinned Caddy 2.8.4, Compose 2.30.3, uv 0.12.22, Vercel CLI 66.5.0. ECR scan on push | Actions pinned by major tag, not SHA. `pgvector:pg18` floats. ECR tags are mutable |
| Network and host access | No SSH port; Session Manager only. Containers on a fixed-IP bridge. `pg_hba` admits only the API and worker IPs internally | Default VPC public subnet, egress open to `0.0.0.0/0` |

## 8. Reliability and operations

Each push to `main` runs CI, then deploys only what changed. The workflow builds an arm64 image tagged with the commit SHA; SSM pulls it, migrates and restarts; the workflow waits for `/api/health`. Rollback means redeploying an earlier SHA (ECR keeps ten). Eight CloudWatch alarms email me. A dead host auto-recovers, a hung OS reboots, crashed containers restart. An unreachable JWKS returns 503, not a false 401.

_Status, 2026-11-25:_ the API is live at `api.getcko.pocketgang.app`. The first automated run failed at the OIDC step, so the dashboard's first deploy is still pending. Commit `f4e2f95` fixed the trust policy. [ASK DAVID: has a rerun since deployed the dashboard?]

## 9. Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| EC2 host hardware | Everything down | `StatusCheckFailed_System` for 2 minutes | Alarm action recovers the instance onto new hardware with the same IP and volumes |
| Guest OS hangs | Everything down | `StatusCheckFailed_Instance` for 3 minutes | Alarm action reboots it |
| A container crashes | API or widget errors | Compose healthchecks; `ApiHealthy` below 1 for 3 minutes | `restart: unless-stopped`; the alarm emails me if it persists |
| Data volume lost | Data loss up to 24 hours | API-down alarm | Restore the last dump from S3 (not rehearsed yet) |
| Vercel or the JWKS unreachable | Dashboard calls return 503; the widget keeps working | Error-log alarm (over 10 lines in 5 minutes) | Recovers by itself once Vercel answers |
| Model provider slow or down | A widget task fails with a clear error | Provider warnings in logs; error alarm | Connection retries, configured fallbacks; uncertain calls record conservative spend |
| Worker dies mid-job | A task or ingestion stalls | Error logs | Leases expire (3 minutes for tasks, 10 for ingestion) and another loop reclaims; ingestion gives up after 3 attempts |
| Disk or memory fills | Slowdowns, then failures | Disk over 80%, memory over 90% or CPU over 80% for 15 minutes | Grow the volume or move to `t4g.medium` with one variable |

## 10. Operations runbook

**Deploy.** Push to `main`. Or open Actions, run "Deploy" with `both`, `backend` or `frontend`. Without GitHub: build with `docker buildx build --platform linux/arm64 -f config/docker/api.prod.Dockerfile`, push to ECR, then run the command from `terraform output deploy_command` with the tag.

**Roll back.** Pick a tag from the last ten in ECR (`aws ecr describe-images`). Run the deploy document with that tag: `aws ssm send-command --document-name getcko-prod-deploy --parameters ImageTag=<sha>`. The GitHub workflow always deploys its own commit, so this runs from my AWS profile. Migrations only go forward, so check that the old image works with the new schema first.

**Restore.** List dumps with `aws s3 ls s3://<data_bucket>/backups/`. Open a shell with `aws ssm start-session --target <instance_id>`, copy the dump to `/data/backups`, then run `pg_restore` into Postgres. Copy files back with `aws s3 sync s3://<data_bucket>/knowledge/ /data/knowledge`. Take a fresh backup first with `sudo systemctl start getcko-backup`.

**Rotate a secret.** For the OpenAI key: `aws ssm put-parameter --overwrite --type SecureString --name /getcko/prod/openai-api-key`, then redeploy. For a DB password, run `terraform apply -replace='random_password.db["getcko_app"]'` and redeploy. `render-env.sh` runs `ALTER ROLE … PASSWORD` from SSM on every deploy. For an auth role, also update Vercel and the GitHub secret. The credential key is never rotated in place; that makes stored provider keys unreadable.

**Investigate an incident.** Start from the alarm email and `terraform output dashboard_url`. The "Recent errors" widget runs Logs Insights over the container log group. On the host: `cd /opt/getcko && sudo docker compose ps`, then `sudo docker compose logs -f api worker`.

## 11. Cost breakdown

| Component | What drives the cost | Monthly cost |
|---|---|---|
| EC2 `t4g.small`, 20 GiB gp3 root, Elastic IP | One instance, always on | Inside the $30 AWS budget |
| EBS data volume, gp3 20 GiB | Size | Inside the $30 AWS budget |
| S3 backups and file copy | Dumps kept 30 days, old versions 7 to 30 days | Inside the $30 AWS budget |
| ECR | Ten arm64 images | Inside the $30 AWS budget |
| CloudWatch | Logs kept 30 days, 4 host metrics every minute plus a log metric, 8 alarms, 1 dashboard | Inside the $30 AWS budget |
| SSM, SNS, Budgets | Parameters, email alerts | Inside the $30 AWS budget |
| ALB, NAT gateway, RDS | Not provisioned | $0 |
| Vercel, Cloudflare, Resend | Outside AWS | Not recorded in the repo |
| OpenAI / Anthropic | Tokens per call, reserved before each call | Usage-based; one 86-run benchmark round cost $0.92 |

[ASK DAVID: per-line AWS figures from Cost Explorer, once the `project` cost allocation tag is active.] The budget alerts at 80% of actual and 100% of forecast spend.

## 12. How I approached problems

**Slow dashboard.** I traced each proxied call. Next.js checked the session in Postgres and signed a new JWT before FastAPI started, which cost 100–300 ms per call and multiplied across parallel requests. I cached tokens per session and added React Query. I also pinned Vercel functions next to the database.

**A database for a host without fixed IPs.** I couldn't allowlist Vercel, so `pg_hba` admits remote logins only for two auth roles, over `hostssl` with SCRAM. Caddy's Let's Encrypt certificate is copied into Postgres, so clients use `verify-full`.

**A deploy role that never matched.** The first deploy couldn't assume the AWS role. I compared the trust policy with the token's `sub` claim. The repository sends GitHub's immutable subject, with owner and repository IDs, not `repo:owner/name`. I changed the condition to that subject, so a renamed repository can't inherit the trust.

## 13. What I'd do at 10× scale

Move the database to Multi-AZ RDS PostgreSQL with point-in-time recovery. Split the API and workers into ECS services across two AZs behind an ALB, scaling workers on queue depth. Move files to S3, use private subnets and finish ADR 0009. This removes the single point of failure and lets model-bound workers scale independently.

## 14. What I'd do differently

- **Remote state from day one.** Local state holds the generated passwords. An encrypted S3 backend is sitting commented out in `versions.tf`.
- **Rehearse a restore before the first deploy.** Backups without a timed restore are a hope, not an RTO.
- **Settle the auth hosting first.** Picking Vercel plus Better Auth before the hosting shape is what opened 5432. ADR 0009 now has to undo it.
- **Deploy by digest.** I'd pin Actions to SHAs and make ECR tags immutable, so a tag always means one image.
- **Check the OIDC subject before the first run.** `gh api repos/<owner>/<repo>/actions/oidc/customization/sub` would have shown the format in one call.

## 15. Numbers I can quote

- **$30/month** AWS budget, alerts at 80% actual and 100% forecast (`variables.tf`, `monitoring.tf`).
- **2 GiB** RAM on `t4g.small`, with container limits of 300 + 64 + 450 + 600 MiB, about **1.4 GiB**, plus 2 GiB swap (user data).
- **40** Postgres connections, 64 MB shared buffers.
- **60 s** JWT, reused until **20 s** remain; the API rejects lifetimes over **120 s** (proxy, `saas/auth.py`).
- **100–300 ms** per proxied call before token caching (`access-token-cache.ts`).
- **1 MB** JSON and **20 MB** upload limits; **30 s** proxy timeout.
- **60 s** provider timeout, **3** connect attempts, **120 s** planning cap.
- Leases: **3 min** for tasks, **10 min** for ingestion, at most **3** attempts and **5,000** chunks.
- Visitors: **10** sessions per 10 minutes, **30-minute** sessions, **50** runs a day by default (1 to 10,000).
- **8** database roles, **8** CloudWatch alarms, **10** images kept, **30-day** logs and backups.
- Deploy: SSM step timeout **900 s**; health wait up to **5 minutes**.
- Benchmark: **75/86 (87%)** across three demo apps for **$0.92** (`docs/06-quality/BENCHMARK.md`).

## 16. More interview questions

**CDK or Terraform?** All my IaC is Terraform; I haven't used CDK yet. The ideas carry over: least-privilege roles, OIDC trust, remote state, plan before apply. I'd expect `cdk diff` to play the role of `terraform plan`, and CloudFormation to own the state.

**Why an SSM document and not `AWS-RunShellScript`?** The deploy role can send only my document, and the document takes only a validated image tag. A stolen token can redeploy an existing image but can't run arbitrary commands.

**What stops a fork or another branch from deploying?** The trust policy requires `aud = sts.amazonaws.com` and an exact `sub` for `main` on this repository's IDs. Other branches and pull requests get a different `sub`.

**How do secrets reach the containers?** At deploy time, the instance role reads `/getcko/prod/*` from SSM and writes mode-600 env files. Nothing secret sits in user data, the image or GitHub.

**How would you cut the RPO from 24 hours?** Move to RDS with point-in-time recovery. On this host, I'd add continuous WAL archiving to S3.

**How do you know the API is up?** Every minute the host curls its own public URL through DNS, the Elastic IP and Caddy. Missing data counts as down, so a dead host alarms too. An outside check would also catch network problems the host can't see.

**How do you keep model spend bounded?** Each call reserves a conservative cost against the organization's budget before any IO, and duplicate request IDs are never resent.

**What happens during a deploy?** `deploy.sh` pulls the images, starts the new API, runs Alembic inside it, then restarts the worker. The gap is short but real, and the new API briefly meets the old schema. Blue/green would need a second host or ECS.

**Why Caddy and not an ALB with ACM?** An ALB costs money monthly before the first request. Caddy gets free certificates and also serves as Postgres's certificate source.

**How would you harden this for a fintech?** Private subnets with no public database, Multi-AZ RDS with KMS keys, CloudTrail, protected environments with approvals, and rate limits at the edge.

## 17. Interview cheat sheet

- One $30/month host runs everything; auto-recover and S3 backups cover its failure.
- Tenant isolation is checked three times: application filters, forced RLS and tenant foreign keys.
- CI stores no AWS keys: an OIDC role limited to `main`, plus an SSM document that takes a tag, never a command.
- Postgres is the queue, the vector store and the system of record.
- I measured dashboard latency, fixed it and recorded the structural fix as an ADR.

**Why not RDS?** It costs money before the first user arrives. I'd switch once customers pay.
**Public 5432?** Only two roles can log in remotely, over TLS with SCRAM. It's a known gap with a planned fix.
**RPO/RTO?** RPO is up to 24 hours, and auto-recover handles host failure. Restore from S3 hasn't been rehearsed yet; that's next.

## Whiteboard version

_Page `Getcko-Simplified` in `prod-architectures.drawio`. Nine boxes, about 3 minutes to draw._

### Drawing order

1. **Users:** stick figure on the left, "members & site visitors".
2. **Edge:** Cloudflare box above them with a dotted "DNS" line, then the Vercel box "dashboard + sign-in" and arrow ① HTTPS.
3. **Compute:** a cloud outline "AWS us-west-2, single AZ". Inside it, the EC2 box "Caddy · API · worker", with arrow ② HTTPS from Vercel. Then arrow ⑤ "widget" from the user, under Vercel, straight into EC2.
4. **Data:** the PostgreSQL cylinder "data · jobs · vectors" with arrow ③ SQL, and S3 "nightly backups" below it.
5. **Externals:** a right-hand column with OpenAI · Anthropic (arrow ④ HTTPS from EC2) and Resend (thin "SMTP" arrow from Vercel).
6. **CI/CD:** GitHub Actions at the bottom, with one dashed arrow into EC2: "OIDC → ECR → SSM deploy".
7. **Annotations:** four sticky notes for cost, security, reliability and next at 10×.

### 60-second narration

"Getcko lets a business set up an AI agent, give it their own knowledge and put a widget on their website. ① Business members open the dashboard, a Next.js app on Vercel that also handles sign-in. Cloudflare only does DNS. ② Vercel calls my API over HTTPS with a 60-second token. The API runs on one Graviton EC2 instance in us-west-2, where Docker Compose runs Caddy for TLS, the FastAPI API and a queue worker. ③ Everything lands in PostgreSQL on the same host: tenant data under row-level security, the job queue, and the vectors for retrieval. It's backed up to S3 every night. ④ The API and worker call OpenAI or Anthropic, and usage is reserved before each call so spending stays bounded. ⑤ Visitors on a customer's site reach the same API from the widget, with a token bound to that site's origin. Deploys come from GitHub Actions: it assumes an AWS role over OIDC, pushes the image to ECR, and has SSM pull, migrate and restart. There's no SSH and no stored keys. It all fits a $30-a-month AWS budget, and the trade-off is one instance in one AZ."

### Likely follow-up questions

- **Security: "Is your database port open to the internet?"** Yes, because Vercel has no fixed outbound IPs and sign-in needs the database. Only the two auth roles may log in remotely, over TLS with SCRAM. A proposed ADR moves sign-in into FastAPI so I can close the port.
- **Reliability: "What if that instance dies?"** CloudWatch alarms recover it onto healthy hardware with the same IP and volume, or reboot a hung OS, and containers restart on their own. If the volume itself is lost, I restore last night's dump from S3. That could lose up to a day of data, and I haven't rehearsed the restore yet.
- **Cost/scale: "Why not ECS and RDS?"** Before the first user, an ALB, NAT gateway and RDS each cost money every month and would break a $30 budget. At 10×, I'd move Postgres to Multi-AZ RDS first, then split the API and workers onto ECS across two AZs.

### What I left out on purpose

VPC, subnet and security group; the four containers; EBS and the Elastic IP; SSM Parameter Store; IAM roles; ECR; CloudWatch logs, metrics, the eight alarms, SNS and Budgets; database roles and `pg_hba`; the systemd timers; Vercel's direct TLS connection to Postgres for sessions; ADR 0009.
