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

## 3. Key decisions and trade-offs

- **EC2-backed ECS, not Fargate.** I needed two AZs for under $45. I looked at Fargate with an ALB (about $75), Fargate alone (about $49), one host (a single point of failure) and Spot (reclaims). I chose two t4g.small hosts with the full stack on each: about $38, plus $1 for the backup key. They idled at about 3% CPU, so I cut the memory reservations and downsized to t4g.micro: about $26, with no failed probe. Cost: I patch AMIs myself, and the agents service scales with the server.
- **A tunnel, not an ALB.** It saves about $25 a month, needs no inbound ports, and includes DDoS protection. Cost: Cloudflare doesn't balance between connectors (143 requests to one copy, 9 to the other), so each copy enforces the full rate limit.
- **No NAT Gateway.** It saves about $32 a month. Each host uses its public IPv4 for outbound traffic only. Cost: tasks use bridge networking.
- **Neon, plus my own backups.** Neon is managed, has pgvector, scales to zero and runs in the same region. Its history covers point-in-time restores, but a deleted project takes that history with it, so I added a second copy in S3 that I control.

## 4. Security

- **Identity:** Better Auth sessions; the desktop app keeps its token in the OS keyring.
- **IAM:** least privilege. The backup task can write new backups but can never list, read or delete them. The app's task role can only assume a send-only SES role. Deploys use GitHub OIDC for `main` only, with no shell access.
- **Network:** no inbound rules and no SSH (SSM Session Manager instead). IMDSv2 with a hop limit of 1, plus iptables, keeps containers off the host role.
- **Next:** egress filtering by domain.

### Encryption

Saved sessions hold sensitive content, so this is the question I expect most.

- **In transit:** TLS on every hop: Cloudflare to the app, the tunnel, Neon with certificate verification (`verify-full`), and every provider.
- **At rest:** the host disks (EBS) are encrypted. Neon encrypts its storage (Neon's own guarantee, not something I configure). Secrets are SecureStrings in Parameter Store. Backups are encrypted with my own customer-managed KMS key, rotated yearly, and the bucket refuses any other key and any non-TLS request.

Disk-level encryption doesn't help if someone gets the database credentials, a backup file, or access as Neon. So I built a second layer (tested on the `dev` branch; production rollout pending): application-level envelope encryption for saved sessions.

1. **Keys:** a second KMS key, `alias/cuekoo-user-data`. Each user gets their own AES-256 data key from KMS, stored only wrapped, in a `user_data_key` table. The server's role may use the key only with the encryption context `purpose = user-data-key`.
2. **Encrypting:** Express seals transcripts, notes, answers and messages with AES-256-GCM before writing them. The owner, column and row are bound as associated data, so a value can't be moved to another row or user.
3. **Cost:** unwrapped keys stay in memory for 5 minutes, so KMS sees about one request per active user per window: about $1 a month.
4. **What I give up:** knowledge bases stay plaintext, because vector and keyword search run inside Postgres. A deliberate trade-off.
5. **Deletion:** deleting an account deletes its wrapped key. Backups keep only the latest copy of the keys, so within days that user's data in the 35-day backups is unreadable too (crypto-shredding).
6. **Its limit:** the AI providers still see plaintext when they answer. This protects stored data, not data being processed.

## 5. Reliability and operations

A push to `main` builds the images, deploys them by digest and rolls out one zone at a time. A circuit breaker rolls back an unhealthy deploy. Migrations are an operator step. Background jobs claim rows or take a lease, so each runs once. Every night a two-container ECS task runs `pg_dump`, checks that the archive reads back, and uploads it to versioned S3, where it's kept for 35 days. A failed or skipped run emails me, as do the CloudWatch alarms, the EventBridge rules, a Route 53 uptime check and a Lambda that polls Soniox's open streams. Restores go into a fresh Neon branch first. In failure drills on production, no probe failed, and a lost host was replaced in under 4 minutes.

## 6. How I approached problems

- **Neon never went idle.** The health check ran every 30 seconds and queried the database, so the compute never suspended. I split the endpoint: `/health` doesn't touch the database, and `/health/db` does, which deploys wait on.
- **A missing security rule.** The metadata block was absent on the first hosts because Docker was still starting during first boot. I now start that unit explicitly, and an instance refresh rolled both hosts.

## 7. What I'd do at 10× scale

Fargate or managed scaling, with an ALB and target tracking. Terraform's `capacity` and `ingress` variables already mark that path. A separate service for the agents. Shared rate limits, and SQS for document indexing. A higher Soniox concurrency limit: today's 100 streams is about 40 people listening at once. Neon read replicas, and Object Lock on the backup bucket.

## 8. Interview cheat sheet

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

