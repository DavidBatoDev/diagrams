# Reusable prompt — architecture diagram + build story

Paste everything below the line into the Claude session in each project worktree.
Replace `<PROJECT>` with the page name: `ImHereTravels`, `Cuekoo`, `Proyekto`, `Debbie`, or `SS-to-Code`.

Run the sessions **one at a time** (or at least don't let two save at the same moment): they all write to the same `.drawio` file.

---

You are documenting the production architecture of this repository for my portfolio and for technical interviews (cloud engineering). Project page name: **<PROJECT>**.

## 1. Research first (read-only)
- Read the README, docs, infrastructure code (Terraform/CDK/CloudFormation/SAM/serverless.yml, Dockerfiles, compose files, ECS task definitions), CI/CD workflows, and environment/config files (names only, never print secret values).
- Build a factual picture of: entry points (DNS, CDN, TLS), compute, data stores, queues/events, external services (payments, LLM providers, auth), secrets handling, networking (VPC, subnets, AZs, security groups), CI/CD, observability, backups.
- **Only draw what the code or config proves.** If something is planned but not implemented, label it "(planned)". If you can't tell (for example the number of users, budget, or traffic), **ask me** instead of guessing. Never invent metrics.

## 2. Diagram — draw.io
- Use the draw.io plugin / tools available in Claude Code to edit the file. If no draw.io tool is available, write valid draw.io `mxfile` XML directly.
- File: `D:\Documents\Diagrams\common-architectures\prod-architectures.drawio`
- Edit **only the page named `<PROJECT>`** (a `<diagram name="<PROJECT>">` element). Create the file or the page if it doesn't exist. **Re-read the file immediately before saving** and keep every other page exactly as it is.
- Contents of the page (1 or at most 2 diagrams):
  1. **Production architecture** (required): official AWS / GCP / Cloudflare shapes where they exist (AWS 2025+ icon set), group boxes for Cloud > Region > VPC > AZ > subnet where relevant, numbered arrows for the main request flow, a separate dashed path for CI/CD.
  2. **Optional second diagram** only if it adds something the first can't show — e.g. the deploy pipeline, a security/trust-boundary view, or a key data flow (webhook, ingestion, agent loop).
- **Compact:** fit on one screen (about 1400×900 px per diagram), consistent spacing, no overlapping lines, labels on arrows short (protocol/action).
- **Text panel** beside each diagram (a text box, 8–12 short lines):
  - What the system does (1 line)
  - Request flow, matching the numbered arrows
  - Security: identity/auth, secrets location, encryption in transit/at rest, network exposure, least-privilege IAM
  - Reliability: AZs/HA, health checks, backups/restore, retries/idempotency
  - Cost/scale decision (e.g. why this size of instance, why serverless)
  - Observability: logs, metrics, alarms
- Add a small title and a "Last updated: <today's date>" note on the page.

## 3. Story — markdown
Write `docs/architecture-story.md` in this repo **and** an identical copy at
`D:\Documents\Diagrams\common-architectures\stories\<PROJECT>.md`. About 500–800 words, plain and confident, first person ("I built…"). Sections:

1. **What I built and for whom** — the problem, the users, and the constraints (budget, team size, expected users/traffic, deadlines, compliance). Ask me for any constraint you can't find in the repo.
2. **Architecture in one paragraph** — matches the diagram.
3. **Key decisions and trade-offs** — 3–5 decisions, each as: *context → options I considered → what I chose → why → what it cost me*. Include cost constraints, managed vs self-hosted, serverless vs containers, single vs multi-AZ.
4. **Security** — authentication/authorization, secrets management, IAM least privilege, network exposure, encryption, data protection, abuse/rate limiting, what I'd harden next.
5. **Reliability and operations** — deploy and rollback, monitoring and alerts, backups and restore, failure modes and how the system degrades.
6. **How I approached problems** — one or two concrete problems I hit (from commits, issues, or docs) and how I diagnosed and solved them.
7. **What I'd do at 10× scale** — the next architecture and why.
8. **Interview cheat sheet** — 5 one-line talking points, plus 3 likely interviewer questions with short answers.

## 4. Rules
- Facts only from the repo or from me. Mark assumptions clearly, or ask.
- Never print or copy secret values, keys, passwords, or connection strings.
- **Cuekoo only:** describe it as a cross-platform desktop AI app built on real-time speech-to-text, RAG over users' own knowledge bases, and customizable AI agents. Never call it a meeting copilot, interview assistant, or call assistant, and never mention hiding from screen share or overlays.
- Don't commit or push unless I ask.
- When done, tell me: the page name you wrote, the files you created, anything you had to assume, and questions you still need me to answer.
