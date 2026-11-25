# DEVCON+ — architecture story

*Last updated: 2026-11-25. Diagram: page `DEVCON+` in `prod-architectures.drawio`.*

## 1. What I built and for whom

DEVCON+ is the member platform for DEVCON Philippines, a volunteer tech community with 11 chapters. Between 500 and 2,000 members use it to register for events, check in with QR tickets, and earn Points+, while officers run events. A team of DEVCON Jumpstart interns built it; I owned the cloud and delivery side (Terraform, CI/CD, the container image, runbooks) and parts of the NestJS gateway. Constraints: a volunteer team, a fixed launch date, and an AWS bill under $20 a month on credits.

## 2. Architecture in one paragraph

A React SPA on Vercel signs users in with Firebase Auth and calls `api.devcon.plus`, an Elastic IP on one EC2 t3.small in ap-southeast-1. nginx terminates TLS and proxies to a NestJS container on localhost. The gateway verifies the token and role, uses Upstash Redis as a fail-open cache, keeps rate-limit counters in Postgres, and reaches Supabase Pro Postgres in the same region with the service-role key. A shrinking legacy path still lets the browser call Supabase directly with a short-lived "bridge JWT". GitHub Actions builds the image to GHCR and deploys over SSM via OIDC. Terraform defines AWS.

### Diagram (simplified)

Numbers match the arrows on the `DEVCON+-Simplified` page and the 60-second narration below.

```text
 [Members, browser] --1 sign-in--> [Firebase Auth]
     |      \
     |       \--2 HTTPS--> [Vercel: React SPA]
     | 3 HTTPS + ID token
     v
 +-------- AWS ap-southeast-1, one AZ --------+
 | EC2 t3.small (Elastic IP, Docker)          |
 |  [nginx: TLS] --4 proxy--> [NestJS API]    |--5 REST--->  [Supabase Postgres: RLS, PITR]
 |                       token, role, chapter |--6 cache-->  [Upstash Redis: cache, limits]
 +--------------------------------------------+--7 SMTP--->  [Gmail SMTP]

 CI/CD: GitHub --> Actions (Jest) --> GHCR :sha --> OIDC role --> SSM SendCommand --> health check
```

## 3. Key decisions and trade-offs

**One EC2 host instead of ECS or an ALB.** The API is stateless and the traffic is community-sized. I weighed Fargate and a load-balanced Auto Scaling group, and chose a t3.small running Compose, nginx and certbot. That avoided the ALB and NAT baseline cost. *Cost:* no HA. A host or AZ failure means downtime.

**EC2 instead of Cloud Run.** The gateway first ran auth only, where Cloud Run at zero minimum instances cost about $0–5 a month. Once it fronted every write and QR scan, 0.8–1.5 second cold starts would land on an officer scanning a queue at the door. An always-on host removed them for a fixed extra cost, and the same image can move back.

**Keyless deploys with OIDC and SSM instead of SSH.** The deploy role trusts only `dev`/`master` and can only `ssm:SendCommand` on one instance, and the host pulls its own image. *Cost:* I wrote a custom poll loop, because the SSM waiter times out at about 100 seconds.

**Polling-first instead of always-on Realtime.** Realtime replication took about 76% of database time, and Supabase caps Realtime connections. Clients now refetch on focus, on reconnect and every 60 seconds, with reads cached in Redis. *Cost:* data can be up to a minute stale.

**A gateway in front of the database.** Authorization moved into tested code. *Cost:* one more service, plus a transition period with two data paths.

## 4. Security

The gateway verifies Firebase tokens and `email_verified`, then applies role guards and chapter/owner scoping. It also validates input against a whitelist, throttles per user (so a venue behind one NAT isn't blocked), and checks Turnstile. Secrets live in a root-only `.env` that's validated at boot and never stored in git, CI or the image (`.dockerignore` excludes `.env*`). Only ports 80 and 443 are public; SSH is open to one admin /32. The app binds to localhost, IMDSv2 is required and EBS is encrypted. An internal audit found RLS policies looser than the gateway, and all were fixed. Next: secrets in Parameter Store, and retiring the bridge JWT.

## 5. Reliability and operations

Deploys run Jest, push a moving `:staging` tag plus an immutable `:staging-<sha>` tag, and check `/api/health` on the host and publicly. Rollback means re-pinning the previous SHA. Docker restarts the container and health-checks it every 30 seconds. CloudWatch alarms go to SNS email. Supabase point-in-time recovery covers the data, and maintenance runbooks add a `pg_dump`, an EBS snapshot and a 503 page. QR check-in is idempotent, and if Realtime fails, data gets staler but stays correct.

## 6. How I approached problems

**A green pipeline that shipped a white screen.** Staging failed with `supabaseUrl is required` even though CI passed. Vercel's sensitive env vars come back empty from `vercel pull`, so the CI build baked in a blank config. I moved the build onto Vercel, made the pipeline check that the *served* bundle contains the config, and made Vite fail on missing env vars.

**A silent certificate time bomb.** While moving AWS accounts, I found that bootstrap never enabled certbot's renewal timer. I fixed it, and bootstrap now warns loudly when renewal isn't scheduled.

**Anyone could mint points.** After the gateway took over, the public anon key in the frontend bundle could still call `SECURITY DEFINER` functions through PostgREST, because the default `PUBLIC` execute grant was never revoked. `increment_member_points` had no authorization check, and `admin_update_user_role` had a guard that a missing JWT turned into `NULL` and skipped. I revoked execute from `PUBLIC`, `anon` and `authenticated` and granted it to `service_role` only. I left the function bodies alone on purpose, because "fixing" the `NULL` guard would have broken the gateway's own service-role call.

**Tuning the wrong thing.** We had drafted five indexes for a slow database. I ran `pg_stat_statements` first. Two indexes already existed under other names, the other three were on tables with 5–16 rows, and the real load was Realtime. We parked the indexes and cut Realtime instead.

## 7. What I'd do at 10× scale

Run the API on an ALB with an Auto Scaling group across two AZs, or on Fargate, with the throttler in Redis. Add Terraform state in S3, 5xx and uptime alarms, and image scanning, and give staging its own host.

## 8. Request lifecycle

One request traced end to end: an officer scans a member's QR ticket at the door (`POST /api/qr/scan`).

1. **Ticket.** The member's app calls `POST /api/qr/registration-token` and gets an HS256 token with a 35-second TTL, so a screenshot is useless a minute later.
2. **DNS.** The officer's phone resolves `api.devcon.plus` through Namecheap BasicDNS to the Elastic IP. There's no proxy or CDN in front of the API.
3. **TLS and edge.** nginx on the host terminates TLS with a Let's Encrypt certificate, adds security headers, caps bodies at 10 MB, sets `X-Forwarded-For`, and proxies to `127.0.0.1:8000` with a 10-second connect timeout and 60-second send/read timeouts.
4. **Flood guard.** Express trusts one proxy hop. The global throttler allows 1,200 requests a minute per key, keyed by the token's `sub` when present, else by IP.
5. **Validation and auth.** The `ValidationPipe` rejects unknown fields. `AuthGuard` verifies the Firebase ID token, requires `email_verified`, and loads the profile from Upstash (30-second TTL), falling back to Postgres on a miss or a Redis error.
6. **Authorization and business limit.** `RolesGuard` requires `chapter_officer`. `RateLimitGuard` calls the `check_rate_limit` RPC for the `qr_scan` bucket (60 a minute). The RPC takes an advisory lock per key and fails closed on any error.
7. **Work.** The service verifies the QR token, loads the registration, event and member, enforces chapter scope and the event's chapter lock, then runs `UPDATE ... SET checked_in = true WHERE checked_in = false`. Only the request that wins that update awards points: one ledger row in `point_transactions`, then the `increment_member_points` RPC.
8. **Logging.** `RequestLoggingInterceptor` logs method, path, status and duration. Docker writes it to its JSON log, and the CloudWatch agent ships it to `/devcon-plus/backend/docker`.
9. **Back to the member.** Their ticket screen polls `/api/registrations/mine` every 5 seconds, with a best-effort Realtime flip on top, and shows "checked in".

Retries are deliberately few. The SPA's `apiFetch` retries once on a 401 after forcing a fresh Firebase token. The legacy supabase-js path has a 15-second timeout and one retry on a timeout or network error. The server sets no explicit timeouts on its Supabase or Firebase calls, so nginx's 60-second read timeout is the outer bound.

## 9. Data and storage

| Where | What | Retention / protection |
|---|---|---|
| Supabase Postgres (ap-southeast-1) | Profiles, chapters, events, registrations, the `point_transactions` ledger, rewards, missions, jobs, news | PITR plus a `pg_dump` before maintenance; schema changes as SQL migrations (71 files) |
| Postgres `rate_limit_log` | One row per rate-limited call: identifier, bucket, time | An hourly `pg_cron` job deletes rows older than 25 hours, just past the longest window |
| Supabase Storage | Event covers (still uploaded from the browser), public brand assets | Covered by Supabase storage policies |
| Upstash Redis | Cached lists (events, jobs, news, rewards, chapters), auth profiles | TTLs of 30 s to 1 h; keys prefixed by environment so staging and prod can share one database |
| EC2 root volume | Compose files, `.env.production`, Docker images and logs; no member data | 8 GB gp3, encrypted; EBS snapshot before maintenance |
| CloudWatch Logs | Bootstrap, Docker, nginx access and error logs | 14 days |
| Terraform state | AWS resource state | Local files, one workspace per account; no remote backend |

Tenancy is by chapter, not by database. Every officer action is checked against the caller's `chapter_id`, and an event can be locked to its home chapter. Points are a ledger: every award, redemption and the annual reset writes a row, so a balance can be explained line by line. Cache keys describe the data, not the caller, so one write deletes one key. Event lists are versioned, so a write bumps a version and every cached page goes stale at once.

One weak spot: there's no separate staging database. Local development and the staging container use the live Supabase project. Some schema was once applied by hand in the SQL editor, and a database built from migrations alone broke sign-up. A catch-up migration fixed it in October 2026.

## 10. Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| Leaked AWS credentials from CI | No stored keys. GitHub OIDC role, trusted only for `dev` and `master`, allowed only `ssm:SendCommand` on one instance | Any push to `dev` can run shell as root on the host. Add branch protection and require approval on staging too |
| Service-role key leak (bypasses all RLS) | Root-only `chmod 600` env file, excluded from git and the image, validated at boot | Hand-managed file. Move to SSM Parameter Store SecureString, read through the existing instance role |
| Browser bypassing the gateway | Execute on `SECURITY DEFINER` RPCs revoked to `service_role`; RLS policies tightened after the audit | Bridge JWT still covers uploads, CSV export and one Realtime channel. Route them through the API and retire it |
| Brute force, signup spam, cost abuse | Postgres-backed buckets (login 5 per 5 min per email, signup 3 an hour), fail closed; server-side Turnstile; global throttler | The throttler keys on an *unverified* `sub` and the first `X-Forwarded-For` hop, both client-controlled. Key on nginx's `$remote_addr` and move it to Redis |
| QR replay or double points | 35-second signed tokens, officer role, chapter scope, atomic check-in update | Ledger insert and balance increment are two calls after the gate. Move them into one RPC |
| Supply chain and CI | `npm ci` from lockfile, tests gate the build, multi-stage image running as non-root | No image scan, `npm audit` or CodeQL gate; actions pinned by tag, not SHA. Add Trivy and pin digests |
| Network exposure | Only 80/443 public, SSH from one /32, app on localhost, IMDSv2 required, encrypted EBS, security headers, strict CSP on the SPA | Default VPC public subnet, no WAF. Close port 22 and use Session Manager only |

## 11. Cost breakdown

| Component | What runs | Monthly cost (source) |
|---|---|---|
| EC2 t3.small, 8 GB gp3, Elastic IP | The API host | Together with CloudWatch: about $16–20 on demand, $11–14 with a one-year Savings Plan (`backend-migration.md` planning estimate, not a bill). Paid from credits |
| CloudWatch and SNS | Agent metrics, 4 log groups at 14 days, 2 alarms, email topic | Included in the estimate above |
| Supabase | Postgres, Storage, edge functions | [ASK DAVID: Free or Pro? Repo docs say Free; Pro is $25/month] |
| Upstash, Firebase Auth, Vercel, GHCR | Cache, sign-in, SPA hosting, image registry | Free or hobby tiers (project showcase doc) |
| Cloud Run (rejected) | Earlier home of the auth gateway | About $0–5 at zero minimum instances; about $10 to keep one warm |

The biggest savings came from what I didn't build: no ALB, NAT gateway, RDS or ECS, which `infra/README.md` lists as deliberate omissions.

## 12. Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| EC2 host or its AZ | API down; SPA, sign-in and data stay up | Status-check alarm (2 × 1 min) to SNS email | Manual: restart, or rebuild with Terraform and restore the env file |
| Container crashes | Brief errors | Docker health check every 30 s (10 s timeout, 3 retries) | `restart: unless-stopped` restarts it. Docker only marks a hung but running container unhealthy; it doesn't restart it |
| Upstash Redis | Slower responses, more database reads | `cache get failed` warnings in the Docker log group | None needed: the cache fails open and refills |
| Supabase or the rate-limit RPC | Writes fail; limited routes (login, scans) return 429 | No 5xx alarm yet; users or logs | Wait for the provider, or restore with PITR |
| Realtime connection cap | Live updates stop for the extra clients | None needed | The client drops the channel on the first error and polling keeps data correct within 60 s |
| Bad deploy | New code broken | Host and public `curl --fail` turn the workflow red | Re-pin the last good SHA, or revert and push |
| GHCR unreachable | Deploy is slower | Workflow log | The script falls back to building on the host |
| TLS certificate not renewed | API unreachable over HTTPS about 90 days later | Bootstrap warning only; no expiry alarm | `certbot renew`, then fix the timer |

## 13. Operations runbook

**Deploy.** Push to `dev` with changes under `server/`, or run `gh workflow run "Deploy backend (staging)"`. Watch the SSM output in the job log. Then confirm with `curl -fsS https://api.devcon.plus/api/health`.

**Roll back.** Find the last good `:staging-<sha>` in the Actions job summary. On the host (Session Manager), `docker pull` that tag, `docker tag` it as `:staging`, and run `docker compose -f docker-compose.ec2.yml up -d` without pulling. Or `git revert` the change and push to `dev` so the pipeline redeploys.

**Restore.** For data, use Supabase PITR to the recorded UTC timestamp, or `pg_restore -d "$SUPABASE_DB_URL" --clean --if-exists <dump>`. For the host, create a gp3 volume from the pre-maintenance snapshot in the same AZ, swap it in as the root device, and start the instance. Both are one-way for newer writes, so they need sign-off first.

**Rotate a secret.** If it's a Supabase or Firebase credential, rotate it at the provider first. Then edit `server/.env.production` on the host, keep it `root:root 600`, run `docker compose -f docker-compose.ec2.yml up -d --force-recreate`, and check `/api/health`. Rotating `QR_JWT_SECRET` only invalidates QR codes issued in the last 35 seconds.

**Investigate an incident.** Start from the alarm email. Run `docker compose -f docker-compose.ec2.yml ps` and `logs --tail=200`, `curl http://127.0.0.1:8000/api/health`, and `sudo tail -n 200 /var/log/nginx/devcon-plus.error.log`. Then search `/devcon-plus/backend/docker` in CloudWatch Logs Insights for 5xx lines from the request logger.

## 14. Numbers I can quote

- **Realtime was ~76% of database time** with 72 profiles over a 102-day window. Cache hit ratio was 100% and load was about 0.6 queries a second (`supabase/diagnostics/FINDINGS.md`, June 2026).
- **8 tables** were published to Realtime before the cut; the Free tier caps Realtime at **200 concurrent connections**.
- **Polling:** every 60 s, plus follow-ups at +5 s and +15 s; the ticket screen polls every 5 s.
- **Throttler:** 1,200 requests a minute per user or IP. **Buckets:** login 5 per 5 min, signup 3 an hour, QR scan 60 a minute, QR generate 10 a minute, org upgrade 3 per 25 hours.
- **Tokens:** QR 35 s (identity QR 300 s); bridge JWT 3,600 s; auth-profile cache 30 s.
- **Deploy:** SSM `executionTimeout` 600 s, polled 60 times at 10 s intervals; the stock waiter gives up at about 100 s.
- **Monitoring:** 4 log groups at 14 days; CPU alarm at ≥ 70% over 2 × 5 min; Docker logs capped at 10 MB × 5 files.
- **Cost:** AWS estimate $16–20 a month on demand, under $20 on credits; Cloud Run cold starts 0.8–1.5 s.
- **Tests:** 222 of 222 passing when the nine-slice gateway migration finished (`backend-migration.md`).

## 15. What I'd do differently

- **Remote Terraform state from day one.** Local state across two accounts worked only because I was careful with named profiles and workspaces. S3 with locking would have made the account move safer.
- **Secrets in Parameter Store before launch.** The plan already named every secret. The hand-managed `.env` was the "acceptable fallback" and it stuck.
- **Real environment separation.** Staging serves the live API domain, dev hits the live database, and the dormant prod slot shares the host. A hand-applied schema change only surfaced months later.
- **Key rate limits on something the client can't forge.** I fixed the shared-venue problem but keyed on headers the client controls.
- **Alert on what users feel.** I alarmed on CPU and status checks; 5xx rate and external uptime matter more.

## 16. Interview cheat sheet

- One t3.small: deliberate about cost, honest about HA.
- No AWS keys in CI: OIDC to a role that can only send SSM commands to one instance.
- Measured the real bottleneck: Realtime, not indexes.
- "Verify the artifact, not the door": CI checks the served bundle.
- Found the RLS gaps the gateway hid, fixed them, and planned to collapse them into one boundary.

**Q: Why not Kubernetes?** One stateless container and a small team; the image moves when scale justifies it.
**Q: Rollback?** Re-pin the last good SHA; automating it on a failed health check is next.
**Q: Host dies?** The API goes down; the SPA, auth and data survive. Two AZs fixes it.

## 17. More interview questions

**Q: Have you used CDK? How would this look in it?** Not yet. My IaC is Terraform. In CDK I'd model it as one stack: an `ec2.Instance` with IMDSv2 and encrypted EBS, a security group, an `OpenIdConnectProvider` and deploy role, log groups, alarms and SNS. The real differences are that state lives in CloudFormation instead of a file I back up, and I'd get loops and types from TypeScript instead of HCL.

**Q: Why does `terraform apply` never replace the instance?** The AMI data source tracks the latest Amazon Linux 2023 image, so I added `lifecycle { ignore_changes = [ami, user_data] }`. OS updates happen in place with `dnf`.

**Q: How did you move AWS accounts?** I built the stack in the new account under its own workspace and pinned profile, set the DNS TTL to one minute, and pointed the A record at the new Elastic IP. Both hosts used the same Supabase and Redis, so a split during propagation was harmless. I destroyed the old stack only after resolvers converged.

**Q: Why does the cache fail open but rate limiting fail closed?** A cache miss only costs latency. A rate-limit miss can mean brute-forced logins or minted points, so I'd rather return a 429.

**Q: Why require IMDSv2?** It blocks the SSRF pattern where a simple GET to the metadata endpoint leaks the instance role's credentials.

**Q: What can the deploy role do if it's stolen?** Run a shell command on one instance and read the result. That's still root on the API host, which is why branch rules matter as much as IAM.

**Q: How would you add 5xx alerting?** A metric filter on the nginx access log group, an alarm on the 5xx count, and an external health check on `/api/health`.

**Q: How do you keep points auditable?** Every balance change also writes a row to the `point_transactions` ledger. Even the annual reset writes a negative row per member instead of zeroing a column.

**Q: How would you cut cost further?** A one-year Savings Plan brings the estimate to $11–14 a month. Graviton (t4g) was in the original plan and would need an arm64 image build.

## Whiteboard version

*Page `DEVCON+-Simplified` in `prod-architectures.drawio`. Nine boxes, about 3 minutes to draw.*

### Drawing order

1. **Users:** a stick figure on the left, labelled "Members & officers, browser".
2. **Frontend edge:** a "Vercel — React SPA + CDN" box above and to the right. Arrow **2 HTTPS**.
3. **Cloud:** a cloud outline labelled "AWS Singapore". Inside it, a rectangle labelled "EC2 t3.small — one AZ, Docker".
4. **API edge:** an "nginx — TLS proxy" box inside the EC2. Arrow **3 HTTPS** straight from the user.
5. **Compute:** a "NestJS API — auth + logic" box next to nginx. Arrow **4 proxy**.
6. **Data**, outside AWS: a "Supabase Postgres — RLS, PITR" cylinder (arrow **5 REST**) and below it an "Upstash Redis — cache, rate limits" cylinder (arrow **6 cache**).
7. **Externals**, in a right-hand column: "Firebase Auth" at the top, with arrow **1 sign-in** from the user running over the top of the diagram. Below it, "Gmail SMTP", with arrow **7 SMTP** from the API.
8. **CI/CD:** a "GitHub → Actions" box at the bottom left, with one dashed arrow into the EC2 labelled "OIDC → GHCR → SSM".
9. **Notes:** four sticky notes. Cost goes above AWS, Security bottom left, Next at 10× under AWS, Reliability under the data stores.

### 60-second narration

"This is DEVCON+, the event and rewards platform for DEVCON Philippines. Between 500 and 2,000 members use it to register for events and check in with QR codes. **One:** a member signs in with Firebase, Google or email, and gets an ID token. **Two:** the React app itself is static files on Vercel's CDN. **Three:** every API call goes over HTTPS to one EC2 instance in Singapore, with the token attached. **Four:** nginx terminates TLS and proxies to the NestJS container on localhost. The API verifies the token and checks the user's role and chapter. **Five:** it reads and writes Supabase Postgres in the same region. **Six:** it caches profiles and lists in Upstash Redis. **Seven:** account emails go out over SMTP. For deploys, GitHub Actions runs the tests, builds a Docker image, pushes it to GHCR, then uses OIDC — no stored AWS keys — to tell the instance through SSM to pull and restart, and checks the health endpoint. The big trade-off is one small instance instead of a load balancer: the AWS side costs under 20 dollars a month, but it isn't highly available. At 10x, that's the first thing I'd change."

### Likely follow-up questions

- **Security: "Can the browser reach the database directly?"** Yes, on a shrinking legacy path. The browser uses a 1-hour bridge JWT for uploads, one Realtime channel and a few tables, so Postgres RLS is the guard there, not the API. An internal audit found policies looser than the API; I fixed all of them, and the plan is to route those calls through the API and retire the token.
- **Reliability: "What happens if that EC2 instance dies?"** The API goes down, but the SPA, sign-in and data survive because they're managed services. Docker restarts a crashed container, the Elastic IP keeps DNS stable, and CloudWatch alarms email me, but a dead host needs manual recovery. An ALB plus an Auto Scaling group across two AZs fixes it.
- **Scale/cost: "What broke first, and what's next?"** Supabase Realtime, not the API. It was about 76% of database time and has a connection cap, so I switched clients to 60-second polling with a Redis cache. The next limit is the single host: an ALB and Auto Scaling group, with the in-memory throttler moved to Redis.

### What I left out on purpose

Namecheap DNS and the Elastic IP; Turnstile CAPTCHA; Vercel functions (link previews, keep-alive cron) and the staging site; the legacy bridge-JWT path to Supabase Storage, Realtime and Edge Functions (Resend); the security group, IMDSv2 and encrypted EBS; IAM roles; the CloudWatch agent, alarms and SNS; Terraform; GHCR SHA tags and rollback; the planned `:8010` production slot; maintenance runbooks.
