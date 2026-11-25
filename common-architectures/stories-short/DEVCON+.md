# DEVCON+ — architecture story

*Last updated: 2026-11-25. Diagram: page `DEVCON+` in `prod-architectures.drawio`.*

## 1. What I built and for whom

DEVCON+ is the member platform for DEVCON Philippines, a volunteer tech community with 11 chapters. Between 500 and 2,000 members use it to register for events, check in with QR tickets, and earn Points+, while officers run events. A team of DEVCON Jumpstart interns built it; I owned the cloud and delivery side (Terraform, CI/CD, the container image, runbooks) and parts of the NestJS gateway. Constraints: a volunteer team, a fixed launch date, and an AWS bill under $20 a month on credits.

## 2. Architecture in one paragraph

A React SPA on Vercel signs users in with Firebase Auth and calls `api.devcon.plus`, an Elastic IP on one EC2 t3.small in ap-southeast-1. nginx terminates TLS and proxies to a NestJS container on localhost. The gateway verifies the token and role, uses Upstash Redis for caching and rate limits, and reaches Supabase Pro Postgres in the same region with the service-role key. A shrinking legacy path still lets the browser call Supabase directly with a short-lived "bridge JWT". GitHub Actions builds the image to GHCR and deploys over SSM via OIDC. Terraform defines AWS.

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

**Keyless deploys with OIDC and SSM instead of SSH.** The deploy role trusts only `dev`/`master` and can only `ssm:SendCommand` on one instance, and the host pulls its own image. *Cost:* I wrote a custom poll loop, because the SSM waiter times out at about 100 seconds.

**Polling-first instead of always-on Realtime.** Realtime replication took about 76% of database time, and Supabase caps Realtime connections. Clients now refetch on focus, on reconnect and every 60 seconds, with reads cached in Redis. *Cost:* data can be up to a minute stale.

**A gateway in front of the database.** Authorization moved into tested code. *Cost:* one more service, plus a transition period with two data paths.

## 4. Security

The gateway verifies Firebase tokens and `email_verified`, then applies role guards and chapter/owner scoping. It also validates input against a whitelist, throttles per user (so a venue behind one NAT isn't blocked), and checks Turnstile. Secrets live in a root-only `.env` that's validated at boot and never stored in git or CI. Only ports 80 and 443 are public, the app binds to localhost, IMDSv2 is required and EBS is encrypted. An internal audit found RLS policies looser than the gateway, and all were fixed. Next: secrets in Parameter Store, and retiring the bridge JWT.

## 5. Reliability and operations

Deploys run Jest, push an immutable `:<sha>` tag, and check `/api/health` on the host and publicly. Rollback means re-pinning the previous SHA. Docker restarts the container and health-checks it every 30 seconds. CloudWatch alarms go to SNS email. Supabase point-in-time recovery covers the data, and maintenance runbooks add a `pg_dump`, an EBS snapshot and a 503 page. QR check-in is idempotent, and if Realtime fails, data gets staler but stays correct.

## 6. How I approached problems

**A green pipeline that shipped a white screen.** Staging failed with `supabaseUrl is required` even though CI passed. Vercel's sensitive env vars come back empty from `vercel pull`, so the CI build baked in a blank config. I moved the build onto Vercel, made the pipeline check that the *served* bundle contains the config, and made Vite fail on missing env vars.

**A silent certificate time bomb.** While moving AWS accounts, I found that bootstrap never enabled certbot's renewal timer. I fixed it, and bootstrap now warns loudly when renewal isn't scheduled.

## 7. What I'd do at 10× scale

Run the API on an ALB with an Auto Scaling group across two AZs, or on Fargate, with the throttler in Redis. Add Terraform state in S3, 5xx and uptime alarms, and image scanning, and give staging its own host.

## 8. Interview cheat sheet

- One t3.small: deliberate about cost, honest about HA.
- No AWS keys in CI: OIDC to a role that can only send SSM commands to one instance.
- Measured the real bottleneck: Realtime, not indexes.
- "Verify the artifact, not the door": CI checks the served bundle.
- Found the RLS gaps the gateway hid, fixed them, and planned to collapse them into one boundary.

**Q: Why not Kubernetes?** One stateless container and a small team; the image moves when scale justifies it.
**Q: Rollback?** Re-pin the last good SHA; automating it on a failed health check is next.
**Q: Host dies?** The API goes down; the SPA, auth and data survive. Two AZs fixes it.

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

"This is DEVCON+, the event and rewards platform for DEVCON Philippines. Between 500 and 2,000 members use it to register for events and check in with QR codes. **One:** a member signs in with Firebase, Google or email, and gets an ID token. **Two:** the React app itself is static files on Vercel's CDN. **Three:** every API call goes over HTTPS to one EC2 instance in Singapore, with the token attached. **Four:** nginx terminates TLS and proxies to the NestJS container on localhost. The API verifies the token and checks the user's role and chapter. **Five:** it reads and writes Supabase Postgres in the same region. **Six:** it caches profiles and keeps rate-limit counters in Upstash Redis. **Seven:** account emails go out over SMTP. For deploys, GitHub Actions runs the tests, builds a Docker image, pushes it to GHCR, then uses OIDC — no stored AWS keys — to tell the instance through SSM to pull and restart, and checks the health endpoint. The big trade-off is one small instance instead of a load balancer: the AWS side costs under 20 dollars a month, but it isn't highly available. At 10x, that's the first thing I'd change."

### Likely follow-up questions

- **Security: "Can the browser reach the database directly?"** Yes, on a shrinking legacy path. The browser uses a 1-hour bridge JWT for uploads, one Realtime channel and a few tables, so Postgres RLS is the guard there, not the API. An internal audit found policies looser than the API; I fixed all of them, and the plan is to route those calls through the API and retire the token.
- **Reliability: "What happens if that EC2 instance dies?"** The API goes down, but the SPA, sign-in and data survive because they're managed services. Docker restarts a crashed container, the Elastic IP keeps DNS stable, and CloudWatch alarms email me, but a dead host needs manual recovery. An ALB plus an Auto Scaling group across two AZs fixes it.
- **Scale/cost: "What broke first, and what's next?"** Supabase Realtime, not the API. It was about 76% of database time and has a connection cap, so I switched clients to 60-second polling with a Redis cache. The next limit is the single host: an ALB and Auto Scaling group, with the in-memory throttler moved to Redis.

### What I left out on purpose

Namecheap DNS and the Elastic IP; Turnstile CAPTCHA; Vercel functions (link previews, keep-alive cron) and the staging site; the legacy bridge-JWT path to Supabase Storage, Realtime and Edge Functions (Resend); the security group, IMDSv2 and encrypted EBS; IAM roles; the CloudWatch agent, alarms and SNS; Terraform; GHCR SHA tags and rollback; the planned `:8010` production slot; maintenance runbooks.

