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
## 4. Request lifecycle: one generation, hop by hop

1. **DNS.** A hand-made CNAME at name.com points `pixel2code.cloud-engineer.dev` at the distribution's `*.cloudfront.net` name. A re-created distribution means editing that record.
2. **TLS at the edge.** CloudFront presents the ACM certificate (issued in us-east-1, SNI, minimum `TLSv1.2_2021`). Both behaviors redirect HTTP to HTTPS.
3. **Page load.** `GET /studio` hits the default behavior. A CloudFront Function rewrites it to `/studio/index.html`, and CloudFront reads it from S3 through OAC with `CachingOptimized`. OAC returns 403 for a missing key, so I map 403 and 404 to `/404.html`.
4. **Sign-in.** The browser calls Supabase directly with the publishable key. `/auth/callback` exchanges the PKCE code for a session. AWS is not involved.
5. **Generate.** The studio sends `POST /api/generate` with the screenshot as a base64 `data:image` URL inside JSON. Picking several models fires one request per model in parallel.
6. **Edge to origin.** `/api/*` uses `CachingDisabled` and `AllViewerExceptHostHeader`, with compression off. CloudFront opens plain HTTP to the Elastic IP's public DNS on port 30800. The origin read timeout is 60 s.
7. **Security group.** Port 30800 accepts only the managed prefix list `com.amazonaws.global.cloudfront.origin-facing`.
8. **k3s.** NodePort → Service → the one backend pod (uvicorn on 8000). The readiness probe on `/health` every 5 s keeps traffic off a pod that isn't ready.
9. **Validation.** Before any OpenAI call: a known stack, a `data:image/` URL of at most 8 MB decoded (else 413), and an allowed model. Bad input gets a 400.
10. **OpenAI.** `AsyncOpenAI(timeout=300, max_retries=3)` with `stream=True` and `max_completion_tokens=16000`. My own loop allows 3 attempts with 1.5 s and 3 s backoff, but only while nothing has been sent.
11. **Back to the browser.** Chunks go out as `text/plain` with `X-Accel-Buffering: no` and `Cache-Control: no-cache`. The studio reads them with `getReader()` and refreshes the sandboxed preview. The status code is already sent, so a mid-stream failure ends with an `<!-- ERROR: ... -->` trailer.
12. **Save.** Only on success, the browser inserts a row into `generations`. RLS checks `user_id = auth.uid()`. The backend logs one line per generation: model, stack and duration.

The tightest limit is CloudFront's 60 s between bytes: fine while streaming, a 504 if the model is silent that long before its first token.

## 5. Data and storage

| Data | Where | Notes |
|---|---|---|
| Profiles | Supabase `public.profiles` | Created on sign-up by a `security definer` trigger with an empty `search_path` |
| History | Supabase `public.generations` | Model, stack, label, full code, duration. Index on `(user_id, created_at desc)` |
| Screenshots | Not stored by me | They pass through the API to OpenAI in memory. History keeps code only |
| Static site | S3 `ss-to-code-site-<account id>` | SSE-S3, versioned, old versions expire after 14 days |
| App logs | CloudWatch `/ss-to-code/app` | Container logs and syslog, 3-day retention. No prompts or code in my log lines |
| OpenAI key | Jenkins credential → k8s Secret `openai` | On the instance's disk |
| CI history | Jenkins home on the 30 GB EBS volume | Last 10 builds, archived Trivy reports |
| Terraform state | Local file, gitignored | An S3 + DynamoDB backend is written in `main.tf` but commented out |
**Tenancy** is row-level: shared tables, every policy keyed on `auth.uid()`. There is no update policy on `generations`, so history is append-only from the client. Deleting a user cascades to both tables.

**Backups.** S3 keeps 14 days of old versions. Terraform and git rebuild everything else in AWS. There are no EBS snapshots and no Jenkins backup. For user data, [ASK DAVID: Supabase plan, and whether you rely on its backups or keep your own dump].

## 6. Security

- **Auth:** Supabase (PKCE); RLS scopes every row to `auth.uid()`.
- **Secrets:** the OpenAI key is a Jenkins credential, and Jenkins writes it into a k8s Secret. There are no AWS keys anywhere.
- **IAM:** the instance role has SSM, the CloudWatch agent, and deploy rights to one bucket and one distribution. IMDSv2 is required.
- **Network:** 30800 is open only to CloudFront; 22 and 8080 only to my IP; shell access is through SSM.
- **Encryption:** TLS 1.2+ at the edge; S3 SSE-S3 with public access blocked; the EBS volume is encrypted by the account-wide default.
- **Untrusted code:** the preview iframe has no `allow-same-origin`. Trivy blocks fixable CRITICAL CVEs. Containers run as non-root.
- **Abuse:** a model allow-list, an 8 MB image cap and a token limit. No rate limit yet.
- **Next:** JWT checks with per-user quotas, WAF rate rules, HTTPS to the origin, and k3s secrets encryption.

## 7. Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| OpenAI key leaks | Server-side only. Jenkins credential → k8s Secret. Trivy scans the repo for secrets | The Secret isn't encrypted at rest in k3s, and the secret scan only reports |
| AWS credentials stolen | No long-lived keys. Scoped instance role. IMDSv2 blocks the simple SSRF path | A shell on the box has the role. `ListDistributions` can't be resource-scoped |
| One user reads another's history | RLS on both tables. The browser only holds the publishable key | RLS isn't tested in CI. Next: policy tests that sign in as two users |
| Cost abuse of `/api/generate` | Model allow-list, 8 MB cap, 16,000-token cap, stack whitelist | No auth and no rate limit on the endpoint. Next: Supabase JWT check, per-user quotas, WAF rate rules |
| Malicious generated code | Iframe with `allow-scripts` only (opaque origin), `postMessage` only | The preview can still make network calls, but can't read the app's cookies or Supabase tokens |
| Supply chain and CI | Pinned Python deps, `npm ci` from a lockfile, Trivy image gate, Next.js patched 15.5.4 → 15.5.29 for CVE-2025-55182 | `user_data.sh` pipes install scripts from the internet (Docker, Trivy from `main`). The repo scan doesn't block |
| Bypassing CloudFront | Security group allows 30800 only from CloudFront's prefix list. 22 and 8080 only from my IP | The prefix list covers every CloudFront distribution, not just mine, and the hop is plain HTTP. Next: a secret origin header or HTTPS origin |
| Jenkins compromise | 8080 limited to my IP. `jenkins` gets sudo for one command only | Jenkins is in the `docker` group and holds a cluster-admin kubeconfig (mode 644), so it equals the box |

## 8. Reliability and operations

Jenkins tests and scans each commit on `main`, then rolls out the image, health-checks it, and syncs the site to S3. Hashed assets are cached as `immutable` and HTML as `no-cache`. It then invalidates CloudFront and smoke-tests the live URL. **Any failure runs `kubectl rollout undo`.** The frontend rolls back through S3 versions (kept 14 days). OpenAI calls get up to 3 attempts, **only before the first byte**, so users never see duplicated code. CloudWatch collects container logs, memory and disk metrics, a CPU alarm and a $43/month budget (my ~$10/week target). Gaps: neither the alarm nor the budget notifies anyone, and there are no EBS or Jenkins backups. If the instance dies, the static site stays up but the API is down until I rebuild the box with Terraform and set up Jenkins again.

## 9. Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| EC2 instance stops or dies | Site loads from S3, but generation fails with a CloudFront 5xx | None automatic. The CPU alarm has no action. I notice or a user tells me | Start it again (the Elastic IP keeps the origin stable) or rebuild with Terraform and redeploy |
| Backend pod crashes or hits its 384Mi limit | Short API outage, since there is one replica | Liveness probe every 20 s; `kubectl get pods` | k8s restarts the pod by itself |
| Bad backend deploy | Usually none | `rollout status` (180 s), `/api/health` on 30800, E2E test through CloudFront | `kubectl rollout undo` in the pipeline's failure handler |
| Bad frontend deploy | Broken pages after the invalidation | E2E only checks `GET /` = 200 and `/api/health` | Rebuild the last good Jenkins build, or restore S3 versions and invalidate `/*` |
| OpenAI errors or throttles | Delay, then an error in the studio | `generation attempt N failed` in CloudWatch | Retries before the first byte; then the user retries |
| Model silent for 60+ s before its first token | CloudFront 504 | CloudFront and browser only, nothing in my logs | None yet. Raise the origin timeout or send an early byte |
| Supabase free tier pauses | Sign-in and history fail; generation still works | The keep-alive Action goes red on a non-2xx | The Action runs a real query every 3 days so it never idles for 7 |
## 10. Operations runbook

**Deploy.**
1. App: push to `main`. Jenkins polls every 8 minutes (`H/8 * * * *`), or I click *Build Now*.
2. Infra: `cd terraform && terraform plan && terraform apply`. Terraform is never run from CI.

**Roll back.**
1. Get a shell: `aws ssm start-session --target <instance-id> --region ap-southeast-1`.
2. Backend: `kubectl -n ss-to-code rollout history deploy/backend`, then `kubectl -n ss-to-code rollout undo deploy/backend`. Images are tagged with the build number and stay local, so the old image is there.
3. Frontend: *Rebuild* the last good Jenkins build, or restore the previous S3 object versions and run `aws cloudfront create-invalidation --distribution-id <id> --paths "/*"`.

**Restore after losing the box.**
1. `terraform apply -replace=aws_instance.box` (AMI and `user_data` drift is ignored on purpose). Bootstrap takes about 5–8 minutes.
2. Unlock Jenkins over SSM: `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`.
3. Re-add the three credentials (`openai-api-key`, `supabase-url`, `supabase-publishable-key`), recreate the pipeline job, and build.
4. If the distribution was re-created, update the name.com CNAME from `terraform output dns_cname`.

**Rotate a secret.**
1. OpenAI: update the `openai-api-key` credential in Jenkins and run a build. The pipeline re-applies the Secret, and the new image tag restarts the pod. Then revoke the old key.
2. Supabase key: update the Jenkins credential and the GitHub Actions secret, then rebuild the frontend (`NEXT_PUBLIC_*` values are baked in).

**Investigate an incident.**
1. `curl -fsS https://pixel2code.cloud-engineer.dev/api/health`. It returns the build number, so I know which release is live.
2. `kubectl -n ss-to-code get pods` and `kubectl -n ss-to-code logs deploy/backend -f`.
3. `aws logs tail /ss-to-code/app --since 1h`. Retention is only 3 days, so I look quickly.
4. A `/api/*` 504 means the pod isn't ready or the prefix-list rule is gone.

**Pause or tear down.** `aws ec2 stop-instances` when idle. `./scripts/teardown.sh` empties every object version, runs `terraform destroy`, then lists anything still tagged `Project=ss-to-code`.

## 11. Cost breakdown

Weekly figures are from the README (ap-southeast-1). Monthly is weekly × 52 / 12.

| Component | Per week | Per month |
|---|---|---|
| EC2 t4g.medium, 24/7 | $7.12 | ~$30.85 |
| EBS gp3, 30 GB | $0.60 | ~$2.60 |
| Elastic IP (public IPv4) | $0.84 | ~$3.64 |
| CloudFront + S3 | $0 (free tier) | $0 |
| CloudWatch logs (3-day retention) | ~$0 | ~$0 |
| Supabase | $0 (free tier) | $0 |
| **AWS total** | **~$8.60** | **~$37** |
| OpenAI | Billed separately | [ASK DAVID: typical monthly OpenAI spend] |

EC2 is about 83% of the bill, so I run on demand: 3 days costs about $3.70, and the Elastic IP keeps the CloudFront origin stable across stop/start. The $43/month budget sits just above the 24/7 figure.

## 12. How I approached problems

**The first build on a fresh box failed at "load into k3s".** Importing into k3s's containerd needs root, and the `jenkins` user couldn't get it. Instead of granting broad root access, I added a sudoers rule for exactly `k3s ctr images import -` and baked it into `user_data.sh`.

**GitHub webhooks never arrived.** Port 8080 was locked to my IP. Opening it would have exposed the CI server, so I switched to polling `main` every 8 minutes.

**The S3 bucket lookup took two fixes.** Jenkins finds the bucket from the distribution's S3 origin with a JMESPath query. My first versions filtered the origins inside a projection over all distributions, which yields nested lists, not one name. The fix pipes out the first matching distribution with `| [0]` and only then filters its origins. That lookup means no Terraform outputs are copied into Jenkins, so destroy and re-create needs no pipeline change.

**A routine `terraform apply` could have replaced the whole box.** The AMI data source always picks the newest Ubuntu image, and editing `user_data.sh` forces replacement. I added `ignore_changes = [ami, user_data]` so Jenkins and k3s don't vanish without warning. Replacement is now a deliberate `-replace`.
## 13. Numbers I can quote

- **~$8.60/week** for AWS ($7.12 EC2, $0.60 EBS, $0.84 EIP); ~$3.70 for a 3-day run; **$43/month** budget. *(README cost table, `frontend.tf`)*
- **4 GB** RAM plus **2 GB** swap on t4g.medium, **30 GB** gp3. *(`variables.tf`, `user_data.sh`, `main.tf`)*
- Pod: **1** replica, requests **50m / 128Mi**, limits **500m / 384Mi**, **5** revisions kept for rollback. *(`k8s/app.yaml`)*
- Limits: **8 MB** image, **16,000** completion tokens, **6** output stacks, **5** models on the allow-list. *(`main.py`, `prompts.py`)*
- Retries: **3** attempts, **1.5 s / 3 s** backoff, before the first byte only; OpenAI client timeout **300 s**. *(`main.py`)*
- CloudFront: **60 s** origin read timeout, `TLSv1.2_2021`, hashed assets cached **1 year**. *(`frontend.tf`, `Jenkinsfile`)*
- Pipeline: **40-min** timeout, **10** builds kept, polls every **8 min**, **180 s** rollout wait, E2E retries **12 × 10 s**. *(`Jenkinsfile`)*- Supabase keep-alive every **3 days**, against a **7-day** pause. *(`supabase-keepalive.yml`)*
- **6** backend tests; **66** commits from Sep 2025 to Nov 2026. *(`tests/test_api.py`, git log)*
## 14. What I'd do at 10× scale

Abuse and the single point of failure would hurt first, not capacity. I'd authenticate `/api/generate` with the Supabase JWT, add per-user quotas and WAF rate rules, and move the API to ECS Fargate across two AZs behind an ALB with HTTPS to the origin. I'd also move CI to GitHub Actions with OIDC and ECR, put Terraform state in S3 with locking, and send alarms to SNS. S3, CloudFront and Supabase stay as they are.

## 15. What I'd do differently

- **Guard the rollback.** `post { failure }` runs `rollout undo` for any failed stage. If lint or Trivy fails before a deploy, it rolls a healthy release back one revision. I'd set a flag after the deploy stage and only undo when it's set.
- **One retry layer, not two.** The OpenAI SDK retries 3 times inside each of my 3 attempts, so one click can become up to 12 upstream calls. I'd set `max_retries=0` and own the policy in one place.
- **Auth on day one.** A JWT check is small; skipping it made cost abuse my biggest risk.
- **Wire alerts when I create them.** An alarm and a budget that notify nobody are only half done. An SNS topic and a budget email would have taken minutes.
- **Load the newest history.** The studio reads `generations` ascending with `limit(50)`, so a heavy user sees their oldest 50, not their latest. It should sort descending.

## 16. Interview cheat sheet

- One origin: CloudFront serves S3 and routes `/api/*`, so there's no CORS and only CloudFront can reach the API.
- Real Kubernetes on a ~$7/week Graviton VM, with automatic rollback.
- No AWS keys: the instance role is scoped to one bucket and one distribution.
- Retry only before the first streamed byte.
- I name my gaps: one AZ, an unauthenticated API, HTTP to the origin.

**Q: Why not EKS?** Its control plane costs more than my weekly budget. k3s gives the same objects and rollback.
**Q: What if the EC2 instance fails?** The site stays up from S3. The API is down until I rebuild with Terraform and redeploy.
**Q: How do you protect the OpenAI bill?** Today with the model allow-list, the size cap and the token limit. Next come JWT checks, per-user quotas and WAF rate rules.

## 17. More interview questions

**Q: You use Terraform. How would you handle CDK?** I haven't used CDK yet; all my IaC is Terraform. The concepts carry over: state, plan before apply, least-privilege roles. CDK synthesizes CloudFormation, so stacks hold the state instead of a state file. I'd learn it on the job.

**Q: Why OAC instead of a public bucket?** A public website endpoint only speaks HTTP and exposes the bucket. With OAC, the bucket blocks all public access and the policy allows `s3:GetObject` only when `AWS:SourceArn` is my distribution.

**Q: Can someone skip CloudFront and hit the API?** Not from the open internet. The security group allows 30800 only from CloudFront's origin-facing prefix list. But that list covers every distribution, so I'd add a secret header that the API checks, or move to an HTTPS origin.

**Q: What does IMDSv2 buy you?** It requires a session token from a PUT request. A simple SSRF bug that can only make GET requests can't read the instance role's credentials.

**Q: How do you know a deploy worked?** Three checks: `kubectl rollout status`, `/api/health` on the NodePort, then `GET /` and `/api/health` through the real CloudFront URL. `/health` returns the build number, so I can see which release is live.

**Q: Why isn't Terraform in the pipeline?** It changes rarely and can delete things. The app pipeline only touches the app. The next step is remote state in S3 with locking, `plan` in CI, and `apply` after approval.

**Q: How would you move the OpenAI key to an AWS-native store?** Secrets Manager or SSM Parameter Store, read with the workload's role. On Fargate the task definition injects it, so Jenkins never sees it.

**Q: What's the biggest risk today?** The unauthenticated generate endpoint. Anyone who finds it can spend my OpenAI budget within the limits I set. The fix is a Supabase JWT check, per-user quotas and WAF rate rules.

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
