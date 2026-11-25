# Cuekoo Terraform: guided tour

*`D:\Documents\GitHub\cue\deploy\` at commit `bb6f0d6` (2026-11-25). Open the files in this order. 🔎 = what to look for, 🗣️ = what to say.*

## 0. Layout
`terraform/` holds the GitHub OIDC provider and the Health alert. `terraform-ecs/` ★ is production. `terraform-ses-access/` is the SES role in the other account.
🗣️ "Three roots, three state files: a plan in one can never touch another."

## 1. `versions.tf`, state and guard rails
🔎 `backend "s3"` with `use_lockfile`, `allowed_account_ids`, `default_tags`
- State is encrypted in S3, with native S3 locking (no DynamoDB table).
- The provider refuses any other AWS account.
- Every resource is tagged `project = cuekoo`.

🗣️ "Remote locked state, and a wrong profile fails instead of deploying elsewhere."

## 2. `variables.tf`, the settings you can change
🔎 `instance_type = t4g.micro`, `host_count = 2`, `ami_parameter`, the `validation` blocks on `capacity` and `ingress`
- The AMI comes from AWS's public SSM parameter, so it's always the recommended ECS image.
- Validation allows only `ec2` and `tunnel`. Fargate (~$49) and an ALB (~$25) are written in but blocked.

🗣️ "The upgrade path is a variable away, but guarded until it's built."

## 3. `network.tf`, no NAT, no inbound
🔎 `for_each` subnets with `cidrsubnet()`, no NAT, an empty `aws_default_security_group`, egress-only rules with `setproduct()`
- One VPC with two public subnets, one per AZ. Hosts use their public IPv4 for outbound traffic only, which saves ~$32/month on a NAT Gateway.
- The security group has **no ingress**. Egress is 443 (AWS and providers), 5432 (Neon) and 7844 (Cloudflare Tunnel).

🗣️ "`cloudflared` dials out, so nothing listens. The gap: security groups filter by port, not domain. Network Firewall would fix that for ~$290/month."

## 4. `hosts.tf`, launch template + ASG
🔎 `http_tokens = required`, `hop_limit = 1`, `encrypted = true`, `tag_specifications`, `instance_refresh`
- IMDSv2 with a hop limit of 1 means containers can't reach the host role.
- The root disk is encrypted explicitly, because the AMI snapshot isn't.
- The ASG is fixed at 2 hosts. A refresh starts the new host before ECS drains and stops the old one.

🗣️ "Hosts are disposable. A dead host is replaced and rejoins on its own: under 4 minutes in the drill, zero failed probes."

## 5. `user-data.sh`, first boot
🔎 `ecs.config`, swap, the iptables `DROP` to `169.254.169.254`
- Joins the cluster, adds 2 GB swap (a t4g.micro has 1 GiB of RAM), blocks the metadata service from containers, and installs the CloudWatch agent for memory and disk.

🗣️ *Problem story:* "The iptables rule was missing on the first hosts because Docker was still booting. I started the unit explicitly and rolled both hosts."

## 6. `ecs.tf`, the core ★ (spend the most time here)
🔎 `managed_draining`, the 3 containers with `dependsOn HEALTHY`, `network_mode = bridge`, `spread` + `distinctInstance`, `circuit_breaker`, `ignore_changes`
- **Task:** `agents`, then `server`, then `cloudflared`. Each starts only when the previous one is healthy. They talk over `links`, and no host port is published.
- **Bridge, not awsvpc:** awsvpc tasks on EC2 get no public IP, so they'd need a NAT.
- **Service:** one copy per AZ. Deploys run at 50% minimum healthy, so one zone at a time, and the circuit breaker rolls back a bad deploy.
- **`/health` skips the database**, so Neon can still scale to zero.
- **Migrations** are a separate operator-run task, never run by a deploy.

🗣️ "`ignore_changes = [task_definition]` splits ownership: Terraform owns the infrastructure, CI owns the image. Otherwise every apply would roll production back."

## 7. `secrets.tf`
🔎 Only names and `valueFrom` ARNs, no `aws_ssm_parameter`
- ECS injects SecureStrings when a task starts. Creating them in Terraform would put the decrypted values in state.

🗣️ "Secrets never touch state or the repo."

## 8. `iam.tf`, four roles, one job each
| Role | Allowed |
|---|---|
| host | ECS agent, SSM, CloudWatch agent |
| execution | pull 2 repos, read 3 SSM paths, write 3 log groups |
| task | only assume the SES send role (+ KMS data keys) |
| deploy | push images, register task definitions, update **1** service; OIDC `sub` = main only |

🔎 `aws:SourceAccount`/`SourceArn` on trust policies (confused deputy), `iam:PassedToService = ecs-tasks`
🗣️ "A hijacked workflow can push an image and update one service. It can't run a task, open a shell, or pass a role elsewhere."

## 9. `ecr.tf` + `logs.tf`
🔎 `IMMUTABLE`, `scan_on_push`, keep the last 10 images; log retention 14 days, 3 for `cloudflared` (it can log URLs)
🗣️ "Built once, deployed by digest: what's tested is what runs."

## 10. `backup.tf`, security-dense ★
🔎 KMS key, public access block, 3 `Deny` statements, lifecycle rules, `PutObject`-only role, `dependsOn SUCCESS`, EventBridge `retry_policy`
- Bucket: KMS key you manage, versioned, public access blocked. The policy denies non-TLS requests, any other key, and non-KMS uploads.
- Lifecycle: 35 days for dumps, latest copy only for the data keys.
- Task: `pg_dump`, then a `pg_restore --list` check, then upload only if that succeeded. It runs nightly at 19:00 UTC with an hour of retries and an alarm if it never starts.

🗣️ "Production can write backups but never read or delete them."

## 11. `data-keys.tf`, per-user encryption (built, prod rollout pending)
🔎 `kms:EncryptionContext:purpose = user-data-key`, `ForAllValues` on the context keys
- Each user's AES-256 data key is wrapped by KMS. Deleting the user deletes the key, which makes their backed-up data unreadable too (crypto-shredding).

## 12. `monitoring.tf`, `soniox.tf`, `budget.tf`
🔎 SNS → email; alarms on CPU credits, memory and disk; `for_each` over a map of EventBridge rules (deploy failed, task stopped, service impaired, backup failed, hosts failed); the Soniox Lambda alarm at 30 of 100 streams; the $45 budget
⚠️ The budget's cost tag isn't active in the sponsor's account, so it counts nothing. The CPU-credit alarm is the real cost guard.

---

## 2-minute walkthrough for Carlo
"Three roots, separate state. **Network:** VPC, two public subnets, no NAT, zero inbound. **Compute:** IMDSv2 hop 1, encrypted disks, a fixed two-host ASG with rolling refresh. **ECS:** one three-container task per AZ, circuit-breaker rollback, CI owns the image through `ignore_changes`. **Security:** secrets by name only, four scoped roles, OIDC deploys locked to main. **Data:** write-only, KMS-encrypted backups. **Ops:** EventBridge rules and alarms to SNS."

## Likely follow-ups
- **`for_each` vs `count`?** `for_each` keys by name, so removing one item doesn't shift the rest. `count` is only for on/off switches.
- **Drift?** `plan` shows it. `ignore_changes` covers the one field CI owns.
- **Secrets in state?** Never: only `valueFrom` ARNs.
- **In CDK?** Each file becomes a construct, `cdk diff` replaces `plan`, CloudFormation holds state. Renaming a construct changes its logical ID and replaces the resource unless you use `cdk refactor`.
