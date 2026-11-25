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

## 3. Key decisions and trade-offs

**On-demand serverless.** I needed an API and an agent that cost nothing while beta traffic is idle. The options were VMs, GKE and Cloud Run; I chose Cloud Run with zero minimum instances and capped maximums (20 backend, 3 agent instances), so spend tracks usage and nothing needs patching. The costs were cold starts (softened by CPU boost), Cloud Scheduler for crons, and request timeouts. Long AI runs became client-driven steps (90 s soft, 165 s hard) that stay under the web's 180 s timeout.

**Cloudflare for the edge.** Hosting (Vercel), realtime (Supabase Realtime) and storage (Supabase Storage) were spread across vendors. I moved them to Workers, Durable Objects and R2 for one edge vendor, per-room state and no egress fees. The cost was running two clouds and adding an origin lock.

**Security before scale.** With little budget, I put the free layers in first: Cloudflare's proxy, a secret origin header and an app-level rate limiter. A load balancer with Cloud Armor is written in Terraform but not applied. At about $33 a month it is the first thing the budget goes to, and it is held back only by cost, not design.

**Authorize in code, one region.** Pure RLS policies caused infinite recursion, so the backend authorizes with the service role and RLS remains as defense-in-depth. I moved compute to Singapore, next to the database. Cloud Run spreads instances across zones, but a regional outage would still take the app down.

## 4. Security

Supabase JWTs are verified locally, and guests and MCP clients (PATs, OAuth 2.1) have their own paths. Authorization uses a per-project role ladder and capability checks. Secrets live in Secret Manager and as Wrangler secrets. CI is keyless through Workload Identity Federation, and every workload has its own service account. The PDF worker has no project roles and only five secrets. There is no VPC: Cloudflare adds a secret `X-Origin-Verify` header, and the API returns 403 without it. A global rate limit runs after auth (600/min per user, 300/min per anonymous IP), with TLS on every hop and provider-default encryption at rest. Next come Cloud Armor, alerting and asymmetric JWT keys.

## 5. Reliability and operations

Every deploy ends with a health check, and a revision that fails to boot never takes traffic. Rollback means shifting traffic to an earlier revision, and `edge-rollback.sh` reverses the edge changes in a safe order. Logs go to Cloud Logging and traces to Cloud Trace via OpenTelemetry, but no alerts exist yet. The Free plan has no point-in-time recovery, so I take manual `pg_dump` backups, and migrations can rebuild the schema. When parts fail:

- the rate limiter fails open after 250 ms;
- realtime is fire-and-forget and AI traces still poll;
- PDF crashes stay inside the worker;
- invoice crons are idempotent.

## 6. How I approached problems

**Phantom STALE_REVISION.** AI commits failed even when nobody else had edited the roadmap. I traced it to an authorization cache that kept the whole row, which froze `updated_at` for the cache TTL. I changed it to cache only the verdict and re-read the row (`4c78a4a6`).

**Origin lock rollout.** I ran the check in report mode until browsers, Cloud Scheduler and the realtime Worker all sent the header, and only then enforced it. Cloudflare rejected the first secret because it had a trailing CR from Windows. I rotated the secret and trimmed it in both stacks (`0ea85e1b`).

## 7. How it scales from here

1. **At launch:** apply the ALB and Cloud Armor stack, which adds Cloudflare-only allowlisting, per-client edge throttling and OWASP rules. Then close Cloud Run ingress to the load balancer only.
2. **First paying customers:** move to a paid Supabase tier with daily backups and PITR, replacing the manual dumps, and add SLO alerts.
3. **About 10× beta load:** keep one warm backend instance, add a read replica, and queue long agent runs instead of using client-driven steps.
4. **Later:** consider a second region once cost and data residency justify it.

## 8. Interview cheat sheet

- A team of two to three runs six independently deployed units for under $50 a month, all on-demand.
- Keyless CI through GitHub OIDC and Workload Identity Federation.
- The API is origin-locked to Cloudflare, rolled out report-first.
- Untrusted file parsing is isolated by identity and secrets.
- Cloud Armor is built and costed, and comes first when budget allows.

**Q: Why no VPC?** Cloud Run is fully managed and every dependency is TLS SaaS. Ingress, IAM and the origin lock form the boundary.

**Q: What if Redis dies?** Rate limits fail open and agent sessions rehydrate from Postgres snapshots. Requests degrade but don't fail.

**Q: Biggest risk?** Restoring from a manual dump instead of PITR, and no alerting. Both are fixed in stage 2.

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
  - **Redis:** the rate limiter fails open after 250 ms, and agent sessions rehydrate from snapshots in Postgres, so requests degrade instead of failing.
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

