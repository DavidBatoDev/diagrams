# Reusable prompt — simple whiteboard diagram (the one I draw live)

This is the **follow-up** prompt. Send it in the **same Claude session** in each project worktree, after that session has finished the first prompt (`DIAGRAM_PROMPT.md`). If the session was closed, it still works: step 1 tells Claude to re-read what the first prompt produced.
Replace `<PROJECT>` with the same page name you used in the first prompt: `ImHereTravels`, `Cuekoo`, `Proyekto`, `Debbie`, `SS-to-Code`, or `GetcKo`.

Run the sessions **one at a time**: they all write to the same `.drawio` file.

---

Thanks — the detailed version is done. Next step, building on it.

**Context:** In the previous task you researched this repository and created (a) the detailed production architecture on the `<PROJECT>` page of `D:\Documents\Diagrams\common-architectures\prod-architectures.drawio`, and (b) the build story in `docs/architecture-story.md` (copied to `D:\Documents\Diagrams\common-architectures\stories\<PROJECT>.md`), including any facts I confirmed for you in answers. That detailed diagram is my reference documentation and is **too dense to draw live**.

I'm preparing for cloud engineering interviews. When an interviewer says "draw the architecture", I need to sketch this project from memory in **about 3 minutes** on a whiteboard or in Excalidraw. Make a **simplified version** of the detailed diagram that I can memorize and redraw. **Do not modify the detailed diagram or the existing sections of the story.**

## 1. Source of truth
- Reuse what you already learned in the previous task, including my answers to your questions. If this is a fresh session, re-read the `<PROJECT>` page of `prod-architectures.drawio` and `docs/architecture-story.md` first.
- If anything changed in the repo since the detailed diagram was made, or you're unsure, check the infrastructure code (Terraform/CDK/compose/ECS/SAM, CI workflows).
- Keep it factual: only components the code proves. Don't add anything that isn't there. If the detailed diagram and the code disagree, trust the code and tell me.

## 2. Simplify — rules
- **8–10 boxes maximum** for the main diagram. Merge or drop anything an interviewer doesn't need in the first 3 minutes (individual IAM roles, KMS keys, parameter stores, log groups, tags, ports, CIDRs, version numbers).
- **One main request path**, left to right: user → edge (DNS/CDN/TLS) → compute → data. Number the arrows 1, 2, 3…
- Show only **two levels of grouping** at most: the cloud/account boundary, plus either the VPC or the AZs (only if multi-AZ is a point I'll make). No subnet boxes unless public/private separation is a key point.
- Put external services (payments, LLM providers, email) in **one column** on the right.
- **CI/CD as a single dashed arrow** along the bottom: `GitHub → Actions (OIDC) → registry/deploy`. No more detail.
- Use **plain shapes I can draw by hand**: rectangles for services, cylinders for databases, a cloud outline for the provider, a person/laptop for users. Small official AWS/GCP/Cloudflare icons are fine inside the boxes, but the diagram must still read without them.
- Labels: service name + 2–4 word role (e.g. "ECS on EC2 — API + agents"). Arrow labels: one word (HTTPS, SQL, SSE, webhook).
- Size: fits about 1000×600 px. Large readable text, generous spacing, no crossing lines.

## 3. Annotations (small sticky-note boxes, max 3 lines each)
Add exactly these four, placed next to the part they describe:
- 🔒 **Security** — the 2–3 controls I'd say out loud (e.g. "no inbound ports, tunnel only · secrets in SSM · OIDC deploys, no keys")
- ♻️ **Reliability** — HA, backups, retries/idempotency
- 💰 **Cost/scale decision** — the one trade-off I made and why (e.g. "2× t4g.small instead of ALB + NAT, ~$40/mo")
- 📈 **Next at 10×** — the one change I'd make first

## 4. Save it
- File: the **same** file as the detailed diagram, `D:\Documents\Diagrams\common-architectures\prod-architectures.drawio`.
- Add a **new page named `<PROJECT>-Simplified`** (for example `Cuekoo-Simplified`), placed right after the `<PROJECT>` page. If that page already exists, replace its contents.
- Write **only** to the `<PROJECT>-Simplified` page. **Do not touch the detailed `<PROJECT>` page** or any other project's pages. **Re-read the file immediately before saving** so you don't overwrite pages another session saved in the meantime.
- Use the draw.io plugin/tools in Claude Code; if none are available, write valid draw.io `mxfile` XML.
- Add a small title "<PROJECT> — whiteboard version" and "Last updated: <today's date>".

## 5. Talk track
Append a section `## Whiteboard version` to `docs/architecture-story.md` in this repo **and** to the copy at `D:\Documents\Diagrams\common-architectures\stories\<PROJECT>.md` (create the section if missing; replace it if it already exists). Include:
1. **Drawing order** — numbered steps, the order I draw each box/arrow (users → edge → compute → data → externals → CI/CD → annotations).
2. **60-second narration** — what I say while drawing, plain spoken English, first person, matching the numbered arrows.
3. **Three follow-up questions** the interviewer is most likely to ask about this diagram, with a 1–2 sentence answer each (one about security, one about failure/reliability, one about scale or cost).
4. **What I left out on purpose** — one line listing the details I can add if asked (so I know they exist).

## 6. Rules
- Facts only from the repo, the existing diagram, or me. Ask if unsure; never invent numbers.
- Never print secret values, keys, passwords or connection strings.
- **Cuekoo only:** describe it as a cross-platform desktop AI app built on real-time speech-to-text, RAG over users' own knowledge bases, and customizable AI agents. Never call it a meeting copilot, interview assistant or call assistant, and never mention hiding from screen share or overlays.
- Don't commit or push unless I ask.
- When done, tell me: the `<PROJECT>-Simplified` page name, files changed, the box count, and anything you simplified that I should double-check.
