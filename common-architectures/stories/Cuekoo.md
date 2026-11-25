# Cuekoo: the architecture story

*Diagram: the `Cuekoo` page of `prod-architectures.drawio`. Last updated 2026-11-25.*

## 1. What I built and for whom

I built Cuekoo, a cross-platform desktop AI app (Windows and macOS). It combines real-time speech-to-text, RAG over each user's own knowledge bases, and AI agents that users customize. It's early stage, with about 200 users, built by a team of 3–5 people; I own the cloud side. Constraints: $45 a month for AWS in a sponsor's account, a Product Hunt launch in November 2026, and user content (transcripts, notes, documents) that has to be treated as sensitive.

## 2. Architecture in one paragraph

The desktop app (Tauri) calls `api.cuekoo-ai.com`. Cloudflare ends TLS and sends each request through a Cloudflare Tunnel to one of two ECS tasks, one on a t4g.micro Graviton host in each of two us-west-2 Availability Zones. Each task runs `cloudflared`, an Express API and a private FastAPI agents service. Express owns auth, billing and Neon Postgres with pgvector, and calls the agents service, which calls OpenAI and DeepSeek. Audio goes straight from the app to Soniox with a short-lived key that Express mints. A nightly ECS task backs the database up to S3, encrypted with KMS, and Express seals each user's saved sessions with that user's own data key, wrapped by a second KMS key. Email goes through SES in a second AWS account. The website runs on Vercel, installers are on R2, and GitHub Actions deploys arm64 images through ECR.

### Diagram (simplified)

Numbers match the arrows on the `Cuekoo-Simplified` page and the 60-second narration below.

```text
 [Desktop app]          [Cloudflare]             AWS us-west-2 (no inbound ports)
 Tauri, Win/mac         DNS . TLS . WAF        +----------------------------------+
     |  ---1 HTTPS--->  tunnel endpoint  -2--> | AZ a: ECS task on t4g.micro      |
     |                  (cloudflared dials     |   Express API + FastAPI agents   |
     |                   out from each task)   | AZ b: ECS task on t4g.micro      |
     |                                         |   (same stack)                   |
     |                                         | S3 backups (KMS, write-only)     |
     |                                         | KMS: backup key + per-user keys  |
     |                                         +----------------------------------+
     |                                             | 3 SQL            | 4 HTTPS / SSE
     |                                             v                  v
     +----5 audio (short-lived key)-->  [Soniox]  [Neon Postgres    [OpenAI /
                                                   + pgvector]       DeepSeek]

 CI/CD: GitHub --> Actions (OIDC, main only) --> ECR (by digest) --> ECS rolling, one AZ at a time
```

## 3. Request lifecycle

One chat answer from a custom agent, hop by hop:

1. **DNS and TLS.** The app resolves `api.cuekoo-ai.com` on Cloudflare. The `api` record is a proxied CNAME that the tunnel's route created. TLS ends at the nearest Cloudflare edge.
2. **Edge to tunnel.** The tunnel has two replicas, one per task, each with 4 connections to the Portland and Seattle edges. Cloudflare picks one with no affinity.
3. **Tunnel to Express.** `cloudflared` forwards to `http://server:3000` over the task's bridge network. No container publishes a port on the host.
4. **Express.** An address-keyed limit (60 a minute) runs before the session guard. Then Better Auth checks the session (about 100 ms: two Neon round trips).
5. **Context.** Express loads the custom agent and its knowledge: from a per-process cache (50 entries, 10 minutes) keyed by knowledge base version, or by embedding the question and running an exact pgvector scan plus a keyword search.
6. **Express to agents.** `POST http://agents:8000/v1/agents/{name}/runs:stream` with a shared service token and the user id in a header. The hop adds about 5 ms.
7. **Agents to OpenAI.** Pydantic AI calls `gpt-6-luna` at low reasoning effort. Time to first token was about 3.6 s in production.
8. **Back to the app.** Server-sent events flow back unbuffered.
9. **Write.** Express meters the answer and saves the result in Neon (10 s connect timeout, `verify-full` TLS).

There are no automatic retries here. An upstream failure becomes a typed reason (`unavailable`, `provider-failed`) the app shows.

Listening is shorter. The app asks Express for a Soniox key (`POST /api/stt/token`, 120 per user per 15 minutes). The key expires in 60 seconds, so the app must open its WebSocket by then.

## 4. Data and storage

| What | Where | Notes |
| --- | --- | --- |
| Accounts, sessions | Neon Postgres 18 (`us-west-2`), Better Auth tables | Session cookie `Secure; HttpOnly; SameSite=Lax`; the desktop token lives in the OS keyring |
| Knowledge bases | 4 tables, `vector(1536)` (`text-embedding-3-small`) | Exact scan, no HNSW index yet; weighted keyword search with a GIN index. Caps: 10 knowledge bases per user, 100 documents each |
| Saved sessions | 4 tables: session, transcript turns, AI answers, chat messages | Sealed per user with AES-256-GCM (section 7); production rollout pending |
| Users' data keys | `user_data_key`, one row per user | Only the KMS-wrapped copy; deleted with the account; kept out of dated backups |
| Billing | 13 tables | No email, licence key, device id or anything a user said. Webhook deliveries keyed by `(provider, event_id)`; trial devices keyed by an HMAC of the device id |
| Audio | Never on my servers | Straight from the app to Soniox |
| Backups | S3 `cuekoo-db-backups-<account>` | Nightly at 19:00 UTC, kept 35 days; versioning keeps a deleted object 7 days |
| Logs | CloudWatch | 14 days (server, agents), 3 days (`cloudflared`). Never secrets or user content |
| Installers | Cloudflare R2 `cuekoo-releases` | Written only by the release workflow |

**Tenancy.** Every repository method takes an owner scope as its first argument. The user id comes from the session, never the request. Child tables use composite foreign keys that include `user_id`, so a row can't point at another user's parent. The app connects as `cue_app`, which can read and write rows but can't change the schema. Only the migrate task uses the owner role. Row-Level Security isn't on yet; it comes with organizations.

## 5. Key decisions and trade-offs

- **EC2-backed ECS, not Fargate.** I needed two AZs for under $45. I looked at Fargate with an ALB (about $75), Fargate alone (about $49), one host (a single point of failure) and Spot (reclaims). I chose two t4g.small hosts with the full stack on each: about $38, plus $1 for the backup key. After the cutover, the hosts used about 3% CPU and a third of their memory. So I cut the task's soft memory reservations from 1,216 to 480 MiB and downsized to t4g.micro: about $26, with no failed probe (794 of 794). Cost: I patch AMIs myself, and the agents service scales with the server.
- **A tunnel, not an ALB.** It saves about $25 a month, needs no inbound ports, and includes DDoS protection. Cost: Cloudflare doesn't balance between connectors (143 requests to one copy, 9 to the other), so each copy enforces the full rate limit.
- **No NAT Gateway.** It saves about $32 a month. Each host uses its public IPv4 for outbound traffic only. Cost: tasks use bridge networking.
- **Neon, plus my own backups.** Neon is managed, has pgvector, scales to zero and runs in the same region. Its history covers point-in-time restores, but a deleted project takes that history with it, so I added a second copy in S3 that I control.

## 6. Cost breakdown

On-demand `us-west-2` prices, from the migration plan and the deploy runbook.

| Component | Monthly |
| --- | --- |
| 2 × t4g.micro hosts (2 × $0.0084/h × 730 h) | about $12.26 |
| 2 × 30 GB encrypted gp3 root disks | $4.80 |
| 2 × public IPv4 addresses | $7.30 |
| ECR storage (last 10 images per repository) | about $0.50 |
| CloudWatch Logs | about $1.00 |
| **ECS stack subtotal** | **about $26** |
| KMS key for backups, plus S3 storage and requests | about $1, plus cents |
| Soniox stream monitor (2 alarms, 2 custom metrics; Lambda in free tier) | about $0.80 |
| KMS key for users' data keys (once applied) | $1, plus requests past the free tier |
| **Sponsor's account total** | **about $28 of $45 (about $29 with the data-key key)** |
| Route 53 health check (original account) | about $1.75 |
| SES (original account) | about $0.10 per 1,000 emails |
| Neon | Free plan |
| Vercel, Cloudflare (DNS, tunnel) | Free plans |
| Soniox | per use: $0.24 per listening hour (two channels) |
| OpenAI, DeepSeek | per use |

Not counted: t4g CPU credits beyond the baseline, which an alarm watches. Not added without a decision: Interface VPC endpoints (about $7 each per AZ) and Network Firewall (about $290).

## 7. Security

- **Identity:** Better Auth sessions; the desktop app keeps its token in the OS keyring.
- **IAM:** least privilege. The backup task can write new backups but can never list, read or delete them. The app's task role can only assume a send-only SES role. Deploys use GitHub OIDC for `main` only, with no shell access.
- **Network:** no inbound rules and no SSH (SSM Session Manager instead). IMDSv2 with a hop limit of 1, plus iptables, keeps containers off the host role.
- **Next:** egress filtering by domain.

### Encryption

Saved sessions hold sensitive content, so this is the question I expect most.

- **In transit:** TLS on every hop: Cloudflare to the app, the tunnel, Neon with certificate verification (`verify-full`), and every provider.
- **At rest:** the host disks (EBS) are encrypted. Neon encrypts its storage (Neon's guarantee). Secrets are SecureStrings in Parameter Store. Backups are encrypted with my own customer-managed KMS key, rotated yearly, and the bucket refuses any other key and any non-TLS request.

Disk-level encryption doesn't help if someone gets the database credentials, a backup file, or access as Neon. So I added a second layer: application-level envelope encryption for saved sessions. It's built and tested on the `dev` branch; the production rollout is a six-step runbook I haven't run yet.

1. **Keys:** a second customer-managed KMS key, `alias/cuekoo-user-data`, rotated yearly. The first time a user saves something, Express calls `GenerateDataKey` for an AES-256 key and stores only the wrapped copy, in a `user_data_key` table. The KMS key material never leaves KMS.
2. **Least privilege:** the server's role may call only `GenerateDataKey` and `Decrypt` on that key, and only with the encryption context `purpose = user-data-key` plus the user's id, which Express checks.
3. **Encrypting:** titles, notes, speaker names, transcript turns, AI answers and chat messages are sealed with AES-256-GCM, a random nonce per value, and the owner, column and row bound as associated data, so a value moved to another row or user won't open. Ids, times and counts stay plain because queries read them; Added count columns mean no query reads a sealed one.
4. **Cost:** unwrapped keys stay in memory for 5 minutes, so KMS sees about one request per active user per window: $1 a month, plus $0.03 per 10,000 requests over the free 20,000.
5. **What I give up:** knowledge bases stay plaintext, because vector and keyword search run inside Postgres.
6. **Deletion (crypto-shredding):** deleting an account deletes its wrapped key. Dated backups leave that table out; only `keys/latest.dump`, replaced nightly, holds the keys. Within about three days, nothing in 35 days of backups can open that user's sessions.
7. **Its limit:** the AI providers still see plaintext when they answer. This protects stored data, not data being processed.

## 8. Threat model

| Threat | Control in place | Residual risk / next step |
| --- | --- | --- |
| Leaked AWS keys | No static AWS key in the server path: CI uses OIDC locked to `main`, email a cross-account role, and ECS injects SecureStrings at task start | Operators still use IAM-user CLI profiles. Next: short-lived operator sign-in |
| A container reaching the host role | IMDSv2, hop limit 1, an iptables drop from `docker0`; containers run as non-root (`node`, `cue`) | Root on a host still sees every task's environment |
| One user reading another's data | Owner scope on every query, user id from the session, composite keys with `user_id`, a DML-only app role | No RLS yet; add it with organizations |
| Leaked database credentials, a stolen backup, or access as Neon | Saved sessions sealed per user; data keys wrapped by a KMS key only the server role may use, with a bound encryption context | Rollout pending. Knowledge bases stay plaintext; the running server can still read everything |
| Abuse and runaway spend | Address limits before the session guard, per-user limits after (40 cues a minute, 120 Soniox keys per 15 minutes), metered billing, trial devices by HMAC, an alarm at 30 open Soniox streams | Limits are per process, so a client can get up to 2× across two copies. A Cloudflare WAF rate rule is the backstop |
| Compromised CI or images | Actions pinned to commit SHAs; a deploy role with no RunTask or shell; immutable ECR tags, scanned on push, deployed by digest | The scan found high findings in Debian base packages. Next: newer base images |
| Network exposure | No inbound rule. Egress only on 443, 5432 (Neon) and 7844 to Cloudflare's tunnel ranges | Security groups filter by port, not domain. Network Firewall (about $290) is out of budget |
| Backup theft or tampering | Write-only task role, customer-managed key, TLS-only bucket, versioning | No Object Lock yet; an operator with `kms:Decrypt` can read a backup, though sealed sessions also need the data-key key |
| Forged or replayed payment webhooks | Polar signatures checked (id, timestamp, signature); each event id is stored and applied once; a late event never overwrites a newer one | Depends on keeping `POLAR_WEBHOOK_SECRET` secret |

## 9. Reliability and operations

A push to `main` builds the images, deploys them by digest and rolls out one zone at a time. A circuit breaker rolls back an unhealthy deploy. Migrations are an operator step. Background jobs claim rows or take a lease, so each runs once. Every night a two-container ECS task runs `pg_dump`, checks that the archive reads back, and uploads it to versioned S3, where it's kept for 35 days. A failed or skipped run emails me, as do the CloudWatch alarms, the EventBridge rules, a Route 53 uptime check and a Lambda that polls Soniox's open streams. Restores go into a fresh Neon branch. In failure drills on production, no probe failed, and a lost host was replaced in under 4 minutes.

## 10. Failure modes

| What fails | User impact | Detection | Recovery |
| --- | --- | --- | --- |
| A host or a zone | None seen in the drill; requests in flight on that host fail | `service-impaired` and `task-stopped` EventBridge emails | The ASG launches a host, ECS places the task. Two copies again in under 4 minutes |
| The server process, with `cloudflared` still connected | That copy answers 502 until ECS stops it (health check 10 s × 3) | `task-stopped` email | ECS replaced it in about 70 s in the drill; 49 of 49 probes passed |
| A deploy that can't get healthy | None; the old revision keeps serving | `deployment-failed` email; the workflow run fails | Circuit breaker rollback. In the drill, one zone served alone for about 11 minutes, 382 of 382 probes OK |
| Neon | Signed-in requests fail | Not the uptime alarm (`/health` skips the database); failing requests and logs | Neon's side. Single compute, not addressed |
| OpenAI or DeepSeek | Answers fail with a clear reason | Errors in `/cuekoo/agents` | Wait, or change `AGENTS_MODEL` and roll a new revision |
| Soniox stream limit | New listening can't start | Alarm at 30 of 100 open streams | Ask Soniox for more; it was raised from 10 to 100 on 2026-11-24 |
| Memory on a 1 GiB host | Answers slow down in swap; they don't fail | `host-memory-90` alarm | Set `instance_type = "t4g.small"` and apply |

## 11. Operations runbook

All commands use `P="--profile ckombinator-td --region us-west-2"`.

**Deploy**
1. Push to `main`. The Deploy ECS workflow builds both images on arm64 runners, rolls the service, waits for `COMPLETED`, then checks `/health/db`.
2. If the push has a migration, the workflow stops. Run `aws ecs run-task $P --cluster cuekoo --task-definition cuekoo-migrate ...`, look for `db.migrated` in the log, then run the workflow by hand.

**Roll back**
1. `aws ecs update-service --cluster cuekoo --service cuekoo --task-definition cuekoo-stack:<n>`. No build, just an earlier revision.

**Restore**
1. As an operator: `aws s3 ls` the bucket, then `aws s3 cp` one `.dump` file.
2. Create an empty Neon branch and run `db:app-role` against it.
3. `pg_restore --no-owner --no-privileges --dbname=<owner url> ./cuekoo.dump`, then `db:app-role` again for the grants. Also restore `keys/latest.dump` with `--data-only`, or no sealed session can be read. Compare row counts, and point a spare server at it before any switch.
4. Delete the local file. It holds every user's data.

**Rotate a secret**
1. `aws ssm put-parameter --type SecureString --overwrite` from a file, then run the Deploy ECS workflow by hand (tasks read secrets only at start). Never rotate `DEVICE_ID_PEPPER` or the licence signing key.


## 12. How I approached problems

- **Neon never went idle.** The health check ran every 30 seconds and queried the database, so the compute never suspended. I split the endpoint: `/health` doesn't touch the database, and `/health/db` does, which deploys wait on.
- **A missing security rule.** The metadata block was absent on the first hosts because Docker was still starting during first boot. I now start that unit explicitly, and an instance refresh rolled both hosts.

## 13. Numbers I can quote

- **Cost:** about $26 a month for the ECS stack on t4g.micro ($38 on t4g.small), about $28 with the backup key and Soniox monitor, under a $45 cap. Source: deploy runbook.
- **Drills:** zero failed probes. Host loss back to two copies in under 4 minutes. Instance refresh with 520 of 520 probes OK.
- **Downsizing:** 794 of 794 probes OK. Hosts had been at about 3% CPU and peaked at 36% of memory.
- **Latency:** Express to agents about 5 ms; session check about 100 ms; time to first token about 3.6 s; database round trip about 1.5 ms from the host.
- **Backups:** first run 22 MB, 182 entries, dumped in 8 s and uploaded in 2 s; 35-day retention.
- **Soniox:** a 100-stream limit (about 40 people listening), alerting at 30.
- **Encryption:** 35 sessions and 5,123 transcript turns sealed and read back on `dev`.

## 14. What I'd do differently

- **Rehearse the restore on day one.** Backups went live on 2026-11-24, but I haven't restored one yet.
- **Start with IaC and immutable deploys.** Three hand-run host moves in six weeks each cost downtime and hours.
- **Separate liveness and database checks from the start.** One health endpoint kept Neon awake.
- **Shared rate limits.** Per-process limits suited one host; with two copies and uneven routing, a shared store is cleaner.
- **Make the budget count something.** The $45 budget filters on a cost tag the sponsor hasn't activated, so the CPU-credit alarm is the real guard.

## 15. What I'd do at 10× scale

Fargate or managed scaling, with an ALB and target tracking. Terraform's `capacity` and `ingress` variables already mark that path. A separate service for the agents. Shared rate limits, and SQS for document indexing. A higher Soniox concurrency limit: today's 100 streams is about 40 people listening at once. Neon read replicas, and Object Lock on the backup bucket.

## 16. More interview questions

**Q: Have you used CDK?** No. My IaC is Terraform: three roots with S3 state. The ideas carry over (constructs are like modules, `cdk diff` is like `plan`, CloudFormation holds the state), and I'd learn the constructs on the job.
**Q: How do you keep secrets out of Terraform state?** Terraform only names the parameters. I write values with `put-parameter` from a file, because an `aws_ssm_parameter` resource would copy each value into the state.
**Q: Why bridge networking and not `awsvpc`?** On EC2, `awsvpc` tasks get no public IP, so without a NAT Gateway they can't reach the internet. A t4g also has very few network interfaces and no trunking.
**Q: How does the cross-account SES role work?** The role trusts the sponsor account with a condition on `aws:PrincipalArn`, not the role ARN as principal. That way, a task role that Terraform recreates doesn't silently lose access. CloudTrail logs every `AssumeRole`.
**Q: What can a compromised workflow do?** Push to two ECR repositories, register a task definition and update one service. It can't run a task, open a shell or pass a role to anything but ECS tasks.
**Q: What are your RPO and RTO?** Neon's point-in-time restore comes first; the nightly S3 copy has an RPO of up to a day. A lost host comes back in under 4 minutes. I haven't timed a full restore yet.

## 17. Interview cheat sheet

- Two AZs for about $28 a month: Graviton, no NAT Gateway, no ALB.
- No inbound ports and no SSH; containers can't reach host credentials.
- Built once, deployed by digest, rolled per zone with automatic rollback.
- Backups are write-only from production and encrypted with a CMK.
- Saved sessions are sealed per user with KMS envelope encryption.
- Failure drills on production: zero failed probes.

**Q: Why not Fargate?** About $49 for Fargate alone, over the $45 cap. Switching later is a variable change.
**Q: What if a zone dies?** The other copy keeps serving while ECS and the Auto Scaling group replace it (under 4 minutes).
**Q: Sessions hold sensitive data. How is it encrypted?** TLS everywhere, encryption at rest at every layer, and envelope encryption on top: each user's sessions are sealed with their own AES-256 key, wrapped by KMS. A leaked database or backup is unreadable, and deleting the user's key shreds their data from the backups too. Built and tested; the production rollout is next.

## Whiteboard version

*The `Cuekoo-Simplified` page of `prod-architectures.drawio`: 11 boxes, about 3 minutes to draw.*

### Drawing order

1. **User:** a laptop on the left, "Desktop app: Windows · macOS".
2. **Edge:** a cloud, "Cloudflare: DNS · TLS · tunnel". Arrow **1 HTTPS** from the laptop.
3. **Compute:** a big box "AWS · us-west-2". Inside it, two dashed boxes, AZ a and AZ b, each holding "ECS on EC2: API + AI agents". Arrow **2 tunnel** from Cloudflare, forking to both.
4. **Data:** a cylinder to the right of AWS, "Neon Postgres + pgvector (RAG)". Arrow **3 SQL** from both copies.
5. **Backups and keys:** two boxes inside AWS under AZ b: "S3: encrypted backups" (arrow "backup") and "KMS: per-user keys" (arrow "keys").
6. **Externals,** one column on the right: "OpenAI · DeepSeek" (arrow **4 SSE**), "Soniox" (arrow **5 audio**, from the laptop across the top), "Polar" (webhook in), "Amazon SES" (email out).
7. **CI/CD:** one dashed arrow along the bottom: GitHub → Actions (OIDC) → ECR → rolling deploy.
8. **Notes:** cost (top left), security and reliability (left), next at 10× (under Neon).

### 60-second narration

"Cuekoo is a cross-platform desktop AI app: real-time speech-to-text, RAG over each user's own documents, and agents that users customize.
**One:** the desktop app calls my API over HTTPS. Cloudflare does the DNS and TLS.
**Two:** Cloudflare sends the request down a tunnel to one of two copies of the backend, one in each Availability Zone in us-west-2. Each copy is an ECS task on a small Graviton host, running the Express API and a private Python agents service. The tunnel is dialled out from the task, so the hosts have no inbound ports at all.
**Three:** the API keeps everything in Neon Postgres with pgvector, which is where RAG retrieval happens.
**Four:** the agents service calls OpenAI and DeepSeek and streams the answer back over server-sent events.
**Five:** audio never touches my servers. The app streams it straight to Soniox with a short-lived key that the API mints.
Payments come in as Polar webhooks, email goes out through SES, a nightly task backs the database up to encrypted S3, and each user's saved sessions are sealed with their own key from KMS. Deploys go from GitHub through Actions with OIDC into ECR, and roll out one zone at a time with automatic rollback. The whole AWS side fits under a $45-a-month cap."

### Likely follow-up questions

- **Security: "How does traffic reach a server with no inbound ports?"** `cloudflared` in each task opens an outbound connection to Cloudflare, and Cloudflare sends requests back down it. The security group has no inbound rule, I get a shell through SSM Session Manager, secrets come from Parameter Store when a task starts, and CI assumes a role through OIDC, so there are no static keys anywhere. Saved sessions are also sealed per user with a KMS-wrapped data key.
- **Failure: "What happens if an AZ goes down?"** Cloudflare stops using that tunnel connector and the other copy keeps serving while the Auto Scaling group and ECS bring the second copy back. That took under 4 minutes in a failure drill on production, with zero failed probes. For the database I have Neon's history, plus nightly backups in S3 kept for 35 days.
- **Cost and scale: "Why not Fargate and an ALB?"** Fargate alone came to about $49 a month, and an ALB plus a NAT Gateway would add about $57, against a $45 cap. Two small hosts and a tunnel gave me two AZs for less. At 10× I'd move to Fargate behind an ALB with autoscaling (the Terraform variables for it already exist) and split the agents into their own service.

### What I left out on purpose

IAM roles · the KMS key grants and encryption context · Parameter Store · CloudWatch alarms, EventBridge rules, SNS · the Soniox stream-poller Lambda · the Route 53 uptime check · Vercel (website) and R2 (installers) · the Auto Scaling group and instance refresh · IMDS hardening · VPC, public subnets, no NAT · SES in a second AWS account · ECR scanning and immutable tags · migrations as an operator task · the RAG ingestion flow.
