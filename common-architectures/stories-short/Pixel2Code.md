# Pixel2Code: architecture story

*Last updated: 2026-11-25. Diagram: page `Pixel2Code` in `prod-architectures.drawio`.*

## 1. What I built and for whom

I built Pixel2Code: upload a UI screenshot, and OpenAI streams back a single-file HTML, React or Vue page into a sandboxed live preview. You refine it by chatting, and your history is saved. About 10–50 real users use it. I built it solo with no deadline. The constraints were mine: run it like production, keep AWS spend around **$10 a week**, and run it **on demand**, with a one-command teardown.

## 2. Architecture in one paragraph

name.com CNAMEs `pixel2code.cloud-engineer.dev` to **CloudFront**, which uses an ACM certificate and enforces TLS 1.2+. CloudFront serves a static Next.js export from a **private S3 bucket** (OAC) and sends `/api/*`, uncached, to a **FastAPI pod in k3s** on one **EC2 t4g.medium** in a single AZ. The pod streams OpenAI output back. The browser talks to **Supabase** directly for sign-in (PKCE) and history (RLS). **Jenkins** on the same instance builds, scans and deploys both apps. **Terraform** defines everything in AWS.

### Diagram (simplified)

Numbers match the arrows on the `Pixel2Code-Simplified` page and the 60-second narration below.

```text
 [Users] --1 HTTPS--> +------------- AWS, one region, one AZ -------------+
    |                 | [CloudFront: ACM TLS 1.2+, routing]                |
    |                 |     | 2 static (OAC)         | 4 /api/*            |
    |                 |     v                        v  (prefix-list only) |
    |                 | [S3, private:            [EC2 t4g.medium + k3s:    |--5 stream--> [OpenAI]
    |                 |  Next.js static export]   FastAPI pod]             |
    |                 +----------------------------------------------------+
    |
    +--3 sign-in (PKCE) . 6 save--> [Supabase: Auth + Postgres RLS]

 CI/CD: Jenkins on the EC2 polls GitHub --> test --> Trivy --> k3s import --> rollout --> smoke test
        --> kubectl rollout undo on failure
```

## 3. Key decisions and trade-offs

**Static frontend, one origin.** *Context:* every page renders on the client. *Options:* `next start` on EC2, Vercel, a separate API domain. *Chose:* S3 + CloudFront, with `/api/*` routed to EC2. *Why:* near-free hosting, no CORS, and the API port accepts only CloudFront's prefix list. *Cost:* no SSR, a CloudFront Function for `/studio` → `/studio/index.html`, and plain HTTP from CloudFront to EC2.

**k3s on one VM.** *Options:* EKS (control plane ~$17/week alone), ECS Fargate + ALB, `docker run`. *Chose:* k3s with a NodePort, no load balancer. *Why:* real Deployments, probes and rollback for one VM's price. Graviton gives 4 GB for k3s, Jenkins and builds. *Cost:* one node, one replica, one AZ. I accept that single point of failure.

**Managed Supabase.** *Options:* Cognito + RDS. *Chose:* Supabase Auth + Postgres with RLS. *Why:* no database bill, and the API stays stateless. *Cost:* `/api/generate` doesn't check the session yet. Free-tier projects pause, so a GitHub Action queries it every 3 days.

**Jenkins on the box, no registry.** *Options:* GitHub Actions + ECR. *Chose:* Jenkins with `docker save | k3s ctr images import`. *Why:* it uses the instance role, so there are no AWS keys outside AWS and no registry to pay for. *Cost:* builds share RAM with production, and this breaks at two nodes.

## 4. Security

- **Auth:** Supabase (PKCE); RLS scopes every row to `auth.uid()`.
- **Secrets:** the OpenAI key is a Jenkins credential, and Jenkins writes it into a k8s Secret. There are no AWS keys anywhere.
- **IAM:** the instance role has SSM, the CloudWatch agent, and deploy rights to one bucket and one distribution. IMDSv2 is required.
- **Network:** 30800 is open only to CloudFront; 22 and 8080 only to my IP; shell access is through SSM.
- **Encryption:** TLS 1.2+ at the edge; S3 SSE-S3 with public access blocked; the EBS volume is encrypted by the account-wide default.
- **Untrusted code:** the preview iframe has no `allow-same-origin`. Trivy blocks fixable CRITICAL CVEs. Containers run as non-root.
- **Abuse:** a model allow-list, an 8 MB image cap and a token limit. No rate limit yet.
- **Next:** JWT checks with per-user quotas, WAF rate rules, HTTPS to the origin, and k3s secrets encryption.

## 5. Reliability and operations

Jenkins tests and scans each commit on `main`, then rolls out the image, health-checks it, and syncs the site to S3. Hashed assets are cached as `immutable` and HTML as `no-cache`. It then invalidates CloudFront and smoke-tests the live URL. **Any failure runs `kubectl rollout undo`.** The frontend rolls back through S3 versions (kept 14 days). OpenAI calls retry up to 3 times, **only before the first byte**, so users never see duplicated code. CloudWatch collects container logs, memory and disk metrics, a CPU alarm and a $43/month budget (my ~$10/week target). Gaps: neither the alarm nor the budget notifies anyone, and there are no EBS or Jenkins backups. If the instance dies, the static site stays up but the API is down until I rebuild the box with Terraform and set up Jenkins again.

## 6. How I approached problems

**The first build on a fresh box failed at "load into k3s".** Importing into k3s's containerd needs root, and the `jenkins` user couldn't get it. Instead of granting broad root access, I added a sudoers rule for exactly `k3s ctr images import -` and baked it into `user_data.sh`.

**GitHub webhooks never arrived.** Port 8080 was locked to my IP. Opening it would have exposed the CI server, so I switched to polling `main` every 8 minutes.

## 7. What I'd do at 10× scale

Abuse and the single point of failure would hurt first, not capacity. I'd authenticate `/api/generate` with the Supabase JWT, add per-user quotas and WAF rate rules, and move the API to ECS Fargate across two AZs behind an ALB with HTTPS to the origin. I'd also move CI to GitHub Actions with OIDC and ECR, put Terraform state in S3 with locking, and send alarms to SNS. S3, CloudFront and Supabase stay as they are.

## 8. Interview cheat sheet

- One origin: CloudFront serves S3 and routes `/api/*`, so there's no CORS and only CloudFront can reach the API.
- Real Kubernetes on a ~$7/week Graviton VM, with automatic rollback.
- No AWS keys: the instance role is scoped to one bucket and one distribution.
- Retry only before the first streamed byte.
- I name my gaps: one AZ, an unauthenticated API, HTTP to the origin.

**Q: Why not EKS?** Its control plane costs more than my weekly budget. k3s gives the same objects and rollback.
**Q: What if the EC2 instance fails?** The site stays up from S3. The API is down until I rebuild with Terraform and redeploy.
**Q: How do you protect the OpenAI bill?** Today with the model allow-list, the size cap and the token limit. Next come JWT checks, per-user quotas and WAF rate rules.

## Whiteboard version

*Page `Pixel2Code-Simplified` in `prod-architectures.drawio`. Seven boxes, about 3 minutes.*

**1. Drawing order**

1. Stick figure on the left: **Users** (browser).
2. Big cloud outline: **AWS, one region, one AZ**.
3. Inside it, left: **CloudFront**, "CDN · TLS · routing". Arrow **1 HTTPS** from Users.
4. Cylinder under CloudFront: **S3**, "static site". Arrow **2 static**.
5. Box to the right of CloudFront: **EC2 + k3s**, "FastAPI API, 1 pod". Arrow **4 /api**.
6. Right column, outside the cloud: **OpenAI API** level with EC2, arrow **5 stream**. **Supabase** cylinder above it, "auth + Postgres RLS".
7. Arrow over the top of the cloud from Users to Supabase: **3 auth · 6 save**.
8. **GitHub** box bottom-left, one dashed arrow into EC2: "Jenkins polls → test · scan · deploy".
9. Four sticky notes: Security (near EC2), Reliability (under EC2), Cost (bottom right), Next at 10× (under OpenAI).

**2. 60-second narration**

"Pixel2Code turns a screenshot into front-end code, streamed live. (1) The user hits CloudFront over HTTPS. It's the only public entry point and terminates TLS. (2) The pages are a static Next.js export in a private S3 bucket that only CloudFront can read. (3) The browser signs in directly with Supabase. (4) When you click generate, CloudFront routes `/api` on the same domain to a FastAPI pod in k3s on one Graviton EC2 instance, so there's no CORS. That port only accepts CloudFront's IP range. (5) The API streams OpenAI's output back token by token. (6) The browser saves the result to Supabase, where row-level security keeps each user's data private. For deploys, Jenkins on the same box polls GitHub, tests and scans with Trivy, rolls out to k3s, syncs the site to S3, and rolls back automatically if the smoke test fails. It's one AZ on purpose: about $8.60 a week, run on demand."

**3. Likely follow-ups**

- **Security: "Can anyone call your API?"** Only through CloudFront, because the security group allows the API port from CloudFront's prefix list only. But `/api/generate` doesn't check the user's token yet. The first fix is verifying the Supabase JWT, with per-user quotas and WAF rate limits.
- **Reliability: "What happens if the instance dies?"** The site stays up from S3, but the API is down. It's a single node and a single AZ, which I accept at this scale. I rebuild with Terraform and redeploy. A bad deploy is different: Jenkins rolls it back automatically.
- **Cost/scale: "Why not EKS or Fargate?"** The EKS control plane alone costs more than my weekly budget. k3s gives me real Deployments, probes and rollback for the price of one VM. At 10× I'd move the API to Fargate across two AZs behind an ALB.

**4. Left out on purpose**

name.com DNS + ACM cert (us-east-1), CloudFront Function for index rewrites, VPC/subnet/security group details and ports, Elastic IP, IAM role scope, IMDSv2, SSM access, k8s Secret, Trivy gates, 2-pass S3 cache headers, S3 versioning, CloudWatch logs/alarm, AWS Budget, Supabase keep-alive Action, Terraform (local state).

