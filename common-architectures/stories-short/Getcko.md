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

## 3. Key decisions and trade-offs

**One instance, not ECS + RDS.** An ALB, NAT gateway or RDS instance costs money monthly before any traffic. On $30 with no users, I chose one `t4g.small` with per-container memory limits. _Cost:_ a single point of failure; I own patching and backups.

**PostgreSQL for everything.** Rather than adding SQS/Redis and a vector database, one Postgres holds data, jobs, search and vectors. Leases, approvals and usage reservations commit atomically under row-level security. _Cost:_ queue throughput is bounded by one database.

**Vercel for the dashboard.** Next.js and Better Auth need a server runtime, and Vercel needs no ops. _Cost:_ Vercel has no fixed IPs, so Postgres faces the internet. ADR 0009 (proposed) moves sign-in into FastAPI to close that.

**Keyless, commandless deploys.** Instead of SSH with a stored key, GitHub assumes an OIDC role trusted only for `main`, and SSM runs a document that accepts only an image tag. _Cost:_ no blue/green; releases restart briefly.

**Single AZ.** EBS lives in one AZ; multi-AZ needs a replica. I rely on auto-recover and nightly backups. _Cost:_ up to a day of data loss if the volume dies.

## 4. Security

- **Auth:** HttpOnly sessions, email verification; FastAPI verifies the JWT, then membership, per request.
- **Tenancy:** forced RLS, tenant foreign keys, one database role per job; app roles can't bypass RLS.
- **Visitors:** origin-bound tokens, HMAC-signed identity; pay, delete and send are never automated.
- **Secrets and encryption:** SSM SecureString rendered to mode-600 files at deploy; provider keys AES-256-GCM; encrypted EBS and S3, TLS required.
- **IAM and network:** roles scoped to their own resources; Session Manager instead of SSH; IMDSv2; only 80, 443, 5432 open.
- **Abuse:** usage reserved before every model call; daily limits per signed visitor.
- **Next:** close 5432, add rate limits, encrypted remote Terraform state, a rehearsed restore.

## 5. Reliability and operations

Each push to `main` runs CI, then deploys only what changed. The workflow builds an arm64 image tagged with the commit SHA; SSM pulls it, migrates and restarts; the workflow waits for `/api/health`. Rollback means redeploying an earlier SHA (ECR keeps ten). Eight CloudWatch alarms email me. A dead host auto-recovers, a hung OS reboots, crashed containers restart. An unreachable JWKS returns 503, not a false 401.

_Status, 2026-11-25:_ the API is live. The first automated run failed at the OIDC step, so the dashboard's first deploy is still pending.

## 6. How I approached problems

**Slow dashboard.** I traced each proxied call. Next.js checked the session in Postgres and signed a new JWT before FastAPI started, which cost 100–300 ms per call and multiplied across parallel requests. I cached tokens per session and added React Query. I also pinned Vercel functions next to the database.

**A database for a host without fixed IPs.** I couldn't allowlist Vercel, so `pg_hba` admits remote logins only for two auth roles, over `hostssl` with SCRAM. Caddy's Let's Encrypt certificate is copied into Postgres, so clients use `verify-full`.

## 7. What I'd do at 10× scale

Move the database to Multi-AZ RDS PostgreSQL with point-in-time recovery. Split the API and workers into ECS services across two AZs behind an ALB, scaling workers on queue depth. Move files to S3, use private subnets and finish ADR 0009. This removes the single point of failure and lets model-bound workers scale independently.

## 8. Interview cheat sheet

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

