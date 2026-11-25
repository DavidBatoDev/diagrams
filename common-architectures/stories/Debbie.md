# Debbie: Architecture Story

_Last updated: 2026-11-25 · Diagram: `prod-architectures.drawio`, page "Debbie"_

## 1. What I built and for whom

DEVCON Philippines has 200+ chapter officers who need onboarding answers buried in 15 internal documents. I built Debbie, a chat assistant that answers only from those documents, cites every claim, and refuses honestly when they don't cover a question. I built the backend and the AWS platform alone; the React frontend was co-built with a teammate. The constraints were:
- A deadline: the end of my internship program.
- Compliance: the Philippine Data Privacy Act (RA 10173) and DEVCON's internal data policy, so the documents must never become public and personal data is kept minimal.
- AWS spend at or under $5 a month and OpenAI at or under $10.
- Answers stream token by token.

The cost plan assumes up to 10,000 questions a month.

## 2. Architecture in one paragraph

Vercel serves the React SPA. The browser streams `/ask/stream` through an API Gateway REST API in Singapore to the `live` alias of a Lambda function running FastAPI through Lambda Web Adapter. On a cold start the function reads the OpenAI key from SSM and loads the 135-chunk index from S3 into memory. Hybrid retrieval (NumPy cosine + BM25) feeds a confidence gate, then gpt-4o-mini writes the cited answer. DynamoDB holds rate-limit counters and feedback. An S3 upload triggers an indexer Lambda that builds a validated index version and swaps a pointer to it. Everything is Terraform, deployed by GitHub Actions through OIDC.

### Diagram (simplified)

Numbers match the arrows on the `Debbie-Simplified` page and the 60-second narration below.

```text
 [Officers, browser] --1 HTTPS--> [Vercel: React SPA]
        |
        | 2 stream
        v
 +------------- AWS ap-southeast-1 (serverless, no VPC) --------------+
 | [API Gateway REST] --3 invoke--> [Lambda: FastAPI, "live" alias]   |--6 HTTPS--> [OpenAI]
 |  streaming, 5 rps                   | 4 limit          | 5 index   |
 |                                     v                  v           |
 |                               [DynamoDB]        [S3: docs +        |
 |                               rate limits,       index versions]   |
 |                               feedback              | A1 upload    |
 |                                                     v              |
 |                                         [Lambda indexer] --A2 embed--> OpenAI
 |                                          A3 write index, swap pointer (If-Match)
 +--------------------------------------------------------------------+

 CI/CD: GitHub --> Actions (OIDC) --> plan (read-only role) / apply (approval) --> smoke test --> move "live"
```

## 3. Request lifecycle

One question, `POST /api/v1/ask/stream`, traced hop by hop:

1. **DNS and TLS.** The SPA calls the default regional `execute-api` hostname in ap-southeast-1. There is no custom domain or CloudFront yet, so API Gateway terminates TLS. FastAPI answers the CORS preflight through the proxy, with an allowlist of the production origin and our Vercel previews.
2. **Edge (API Gateway, stage `prod`).** The stage throttle is 5 rps with a burst of 10; `/retrieve` gets 2 rps. Over the limit, the `THROTTLED` gateway response returns 429 with `Retry-After: 5` and CORS headers. Every request writes one JSON access-log line (request ID, source IP, status, latency, integration latency, throttle type) and an X-Ray trace.
3. **Integration.** An `AWS_PROXY` integration in `STREAM` mode calls the `live` alias through `InvokeWithResponseStream`. The integration timeout is 90 s, the same as the Lambda timeout. If Lambda is out of concurrency, the `DEFAULT_5XX` gateway response turns the error into 503 + `Retry-After` instead of a bare 500.
4. **Compute, cold path.** Lambda Web Adapter starts uvicorn and waits for `/api/v1/status`. The app reads the OpenAI key from SSM once, then loads the version named in `index/current.json`, checking SHA-256, shape and normalisation. Init p50 is 2.6 s; the app's own startup, including the S3 index load, is 0.24 s.
5. **Rate limit.** A FastAPI dependency hashes the client IP (taken from the request context, not `X-Forwarded-For`) and runs one atomic DynamoDB `UpdateItem ADD` on `ask#<hash>#<minute>`. The 21st question in a minute gets 429 with `Retry-After` set to the seconds left in the window. If DynamoDB errors, the request goes through and the error is logged.
6. **Index freshness.** At most every 300 s, a warm instance sends a conditional GET (`If-None-Match`) for the pointer. It only downloads a new version when the pointer has moved.
7. **Pipeline.** First a per-instance answer cache (256 entries, 15 min). Then a follow-up question is condensed into a standalone query using the last 6 turns. The query is embedded with `text-embedding-3-small`. Retrieval takes the top 20 by exact cosine plus the top 10 by BM25, fused with rank-only RRF (k = 60). The gate reads raw cosine: ≥ 0.50 is grounded, 0.35–0.50 is grounded but hedged, below 0.35 is an honest refusal. Then gpt-4o-mini streams through Chat Completions (temperature 0.1, max 2,048 output tokens).
8. **External call.** The OpenAI client has a 60 s timeout and 3 SDK retries. A failure becomes an `error` event in the stream, not a 500.
9. **Back to the browser.** NDJSON events arrive as `meta → sources → token* → done`, with invalid citation numbers stripped. If the stream ends without `done`, the UI treats it as an error and retries on the non-streaming `/ask`.

## 4. Data and storage

Single tenant: one organisation, no user accounts. Everything lives in ap-southeast-1, except that questions and document excerpts are sent to OpenAI to generate answers.

| Store | What's in it | Retention / backup |
|---|---|---|
| S3 `debbie-kb-<account>` `docs/` | Source `.docx`/`.txt`/`.md` plus an optional `manifest.json` (file name → title, file ID, Drive link) | Versioning on; noncurrent versions kept 30 days; incomplete multipart uploads aborted after 7 days |
| S3 `index/<version>/` | `chunks.jsonl`, `embeddings.npy` (float32, n × 1536, L2-normalised), `manifest.json` (counts, model, source fingerprint, SHA-256 of both files). About 1 MB | Indexer keeps the newest 10 versions |
| S3 `index/current.json` | The pointer `{version, previous}` | Rollback = rewrite it |
| DynamoDB `debbie-ratelimit` | `pk = scope#sha256(ip)[:20]#minute`, `count`, `ttl` | TTL deletes items a few minutes after their window |
| DynamoDB `debbie-feedback` | `id`, timestamp, request ID, rating, comment, query text. No IP | On-demand; no TTL and no PITR (PITR left out for cost) |
| SSM | `/debbie/prod/openai_api_key` (SecureString, AWS-managed key), `/debbie/prod/alert_email` | Written by script, never by Terraform |
| S3 state bucket | Terraform state, S3-native lock file | Versioned, SSE-S3, TLS-only, created by hand |
| CloudWatch Logs | Lambda JSON logs, API Gateway access logs | 14 days |

Both buckets are private with Block Public Access, `BucketOwnerEnforced`, SSE-S3 and a TLS-only policy. The index and the eval golden set hold internal content, so neither is committed to the repo.

## 5. Key decisions and trade-offs

- **REST API + Lambda.** *Context:* on Cloud Run, the first token after idle took 32.9 s. *Options:* Fargate + ALB (~$25–35 a month, paid while idle), HTTP API, or REST API. *Chose* the REST API because HTTP APIs buffer responses. *Cost:* I had to raise the 29 s timeout, which otherwise silently cuts streams.
- **No vector database.** 135 chunks fit in one NumPy matrix product. Installed packages dropped from 159 to 25 and cold start fell to about 3 s, with identical retrieval. *Cost:* this won't hold for a large corpus.
- **No VPC.** The functions only call public endpoints, and a NAT Gateway would cost ~$32 a month for no security gain. *Cost:* access is controlled by IAM and TLS, not the network.
- **One region.** ap-southeast-1 is closest to the users, and its managed services already span AZs. *Cost:* a regional outage means downtime.
- **Kept gpt-4o-mini.** GPT-6 Luna was 34% cheaper but scored 70–80% faithfulness against a 90% gate.
- **SSM over Secrets Manager.** One third-party key with no AWS-side rotation doesn't need Secrets Manager at $0.40 a secret per month. A standard SecureString with the AWS-managed key is free.
## 6. Cost breakdown

Estimate for 10,000 questions a month (~25k API requests including status and feedback), from my plan's ap-southeast-1 prices. The REST API price was checked with the AWS Price List API.

| Component | Usage | $/month |
|---|---|---|
| Lambda (both functions) | ~25k invocations, ~40k GB-s | 0.00 (always-free tier) |
| API Gateway REST | ~25k requests at $4.25 per million | ~0.11 |
| DynamoDB on-demand | small writes, KBs stored | ~0.05 |
| S3 | a few MB, thousands of GETs | ~0.01 |
| CloudWatch Logs | under 1 GB ingested | 0.00–0.50 |
| X-Ray, SSM standard, SNS email, 6 alarms, budget | free tier / free | 0.00 |
| **AWS total** | | **≈ 0.20–1** |
| OpenAI gpt-4o-mini | $0.00047 per question, measured | ≈ 4.70 at 10k questions |
| OpenAI embeddings | queries + rare re-index | < 0.05 |

Actual DEBBIE-tagged spend at cutover was $0.00. The real cost driver is tokens, not AWS. Left out on purpose: NAT, ALB, WAF (~$6) and provisioned concurrency.

## 7. Security

The chat is anonymous, so security is layered abuse control:
- API Gateway throttles at 5 rps.
- Per-IP limits in DynamoDB hash the IP, which comes from API Gateway's `sourceIp` rather than `X-Forwarded-For`.
- Reserved concurrency becomes the hard ceiling now that the account quota is raised (5 for the API, planned).
- OpenAI has a $10 hard project limit.

The OpenAI key is an SSM SecureString written by a script, so it never enters Terraform state. Function roles are scoped to single prefixes and actions. CI holds no AWS keys. PR plans use a read-only role that is explicitly denied the key and the documents. Apply only works from the approval-gated `production` environment. The bucket is private, encrypted and TLS-only. For the Data Privacy Act, feedback stores no IP, and rate-limit keys hold only a hashed IP that expires within minutes. **Next:** a WAF rule, no long-lived key for my local Terraform runs, removing the last legacy credential from the old Drive integration, and alarming on handled OpenAI errors.

### Threat model

| Threat | Control in place | Residual risk / next step |
|---|---|---|
| OpenAI key leaks | SSM SecureString read only by the two function roles. Never in env vars, image or state. The plan role has an explicit Deny on it. Project-scoped key with a $10 hard limit | Warm instances cache the key, so rotation needs a new version. Rotation tooling sits on an unpushed branch |
| Internal documents exposed | Private bucket, BPA, TLS-only, SSE-S3. The API role reads only `index/*`. The plan role is denied `GetObject`. Docs and index are not in the repo | The chat is public, so answers and 280-character source snippets reach anyone with the URL. Officer sign-in is the fix if DEVCON wants it closed |
| Bot runs up the bill | 5 rps stage throttle, 20 questions/min per IP, account concurrency of 10, $5 budget, $10 OpenAI cap, 4xx-spike alarm | Many IPs get past a per-IP limit. Next: a WAF rate-based rule and reserved concurrency 5 |
| CI supply chain / pipeline abuse | Actions pinned by SHA. OIDC only, no keys. PR role read-only with Denies. Deploy role trusts only `environment:production` (required reviewer). Fork PRs get no token | The deploy role can manage `debbie-*` IAM roles. Python deps are pinned by version, not hash |
| Operator credentials | MFA on my IAM user; `allowed_account_ids` stops applies to the wrong account | Local Terraform still uses a long-lived access key. Next: IAM Identity Center short-lived credentials |
| Personal data (RA 10173) | Feedback has no IP; limiter keys are hashed with a TTL | Access logs keep raw source IPs for 14 days, and feedback text has no TTL. Next: drop the IP from the log format, add a TTL |
| Network | No VPC, nothing listening except API Gateway; uvicorn binds to 127.0.0.1; TLS on every hop | No WAF in front of the default endpoint yet |

## 8. Reliability and operations

`terraform apply` publishes a new Lambda version without moving traffic. `release.py` smoke-tests that exact version with a real streamed answer, and only then moves `live`. Rollback is one command for code, one pointer write for the index, and `vercel rollback` for the web app. Six alarms and a $5 budget send email through SNS. S3 keeps 30 days of object versions and the last 10 index versions. Failure modes:
- Overload returns 503 or 429 with Retry-After.
- If DynamoDB is down, the limiter lets requests through.
- An OpenAI failure becomes a stream `error` event.
- A bad document is refused and the live index stays.

### Failure modes

| What fails | User impact | Detection | Recovery |
|---|---|---|---|
| Lambda concurrency exhausted | 503 + Retry-After, readable by the browser | `debbie-api-throttles` and `debbie-api-5xx` alarms | Automatic once load drops; long term, raise reserved concurrency |
| One IP over its limit | 429 + Retry-After | `debbie-api-4xx-spike` (> 50 in 5 min) | The window resets within 60 s |
| DynamoDB unavailable | None for questions (fail open); feedback returns 503 | Error logs only | Automatic; the concurrency ceiling still caps spend |
| OpenAI down or key invalid | HTTP 200 stream with a friendly `error` event | Not alarmed (known gap) | SDK retries 3 times; fix the key with `set_secrets.py` |
| Broken build | None: the version never gets traffic | `release.py` fails, workflow turns red, Errors alarm | Fix forward; `live` stays where it was |
| Bad document or manifest | None: the live index keeps serving | `debbie-indexer-errors` alarm | Fix the file; the next event rebuilds |
| Index fails to load on cold start | `/ask` returns 503, `/health` says degraded | 5xx alarm, `index_loaded` missing from logs | `kb_admin.py promote <previous>` |
| Stream runs past 90 s | Stream ends without `done` | p95 latency alarm (20 s for 15 min) | The UI retries on non-streaming `/ask` |

### Operations runbook

**Deploy**
1. Merge to `main`. `deploy.yml` runs pytest, then waits for approval in the `production` environment.
2. It builds both arm64 zips (`python scripts/build_lambda.py all`), then runs `terraform -chdir=infra apply`. That publishes a new version, but `live` doesn't move.
3. `python scripts/release.py` smoke-tests that version (`/health` plus a streamed answer), then moves `live`.
4. A public `curl` on `/api/v1/health` must return `"status":"healthy"`.

**Rollback**
1. Code: `python scripts/release.py --rollback`. The alias description stores `previous=<version>`.
2. Knowledge base: `python scripts/kb_admin.py status`, then `kb_admin.py promote <previous-version>`. It validates before writing.
3. Frontend: `vercel rollback`.

**Restore**
1. A deleted or overwritten document: restore its noncurrent S3 version (kept 30 days). The upload event rebuilds the index.
2. A bad index: promote any of the 10 kept versions. Warm instances pick it up within 5 minutes.
3. Feedback has no PITR (a cost choice), so it can't be restored.

**Rotate the OpenAI key**
1. Create a new project key in OpenAI.
2. `python scripts/set_secrets.py --rotate-openai` writes it to SSM from `server/.env` and checks it's the right account first.
3. New cold starts read the new key. Release a new version before revoking the old key, because warm instances still hold it.

**Investigate an incident**
1. The alarm email names the metric. Take the `requestId` from the error body or the access log in `/aws/apigateway/debbie-api-access`.
2. Look at `status`, `latencyMs`, `integLatMs` and `throttled` there to see whether the gateway or Lambda failed.
3. Query `/aws/lambda/debbie-api` with Logs Insights (JSON lines with `index_loaded` and per-stage timings), then open the X-Ray trace.

## 9. How I approached problems

**Throttles looked like crashes.** In a 30-question load drill, 20 requests got a bare `500` with no CORS headers. The access logs showed API Gateway generated those errors itself when Lambda hit the account's 10-concurrency quota, so FastAPI's CORS never ran. I mapped gateway responses to 503 + Retry-After and 429, both with CORS. On the re-run every rejection was readable.

**Lost source documents.** We lost Google Drive access. Each chunk in the old Chroma store was a verbatim slice with character offsets, so I stitched the chunks back together by offset. That rebuilt 11 of the 15 documents byte for byte. Then I re-embedded everything offline.

**Streams ended quietly at 28 s.** Before building anything, I ran a streaming spike. With the default 29 s integration timeout, a 40 s stream ended at ~28 s with HTTP 200 and no error. I set `timeout_milliseconds` to match the Lambda timeout, and the UI now treats a missing `done` event as a failure.
## 10. What I'd do at 10× scale

At 10× the limits are concurrency and tokens, not AWS cost. I would:
- Size reserved concurrency from real traffic (the quota is already raised to 1,000).
- Put CloudFront + WAF on a custom domain.
- Cache repeated answers in DynamoDB.
- Add Bedrock as a fallback provider.
- Move to a managed vector index only once the corpus outgrows memory.

## 11. Numbers I can quote

- **Cold start:** Cloud Run took 25.8 s to first byte and 32.9 s to first token. Lambda init is p50 2.6 s (max 3.4 s over 12 cold starts), and the app starts in 0.24 s including the S3 index load (`docs/eval.md` §3).
- **Warm first token:** 1.86 s on Cloud Run, 1.21 s p50 / 1.76 s p90 on the deployed AWS API (`eval_aws_api_gateway.md`).
- **Memory:** 191 MB used of 1,024 MB (p95).
- **Quality** (26-question golden set, judge pinned to gpt-4o-mini): hit@5 95%, MRR 0.810, section-hit@5 100%, faithfulness 90%, relevancy 100%, citation coverage 100%, honesty on unanswerable 100%, false refusals 0%.
- **Footprint:** 159 pinned packages became 8 direct / 25 installed. The old Chroma store was 129 MB for 135 chunks; the new index is about 1 MB.
- **Cost per question:** $0.00047 on gpt-4o-mini, $0.00031 on GPT-6 Luna (−34%, but 70–80% faithfulness).
- **Limits:** 5 rps / burst 10 (`/retrieve` 2 rps); 20 questions, 10 retrievals and 120 other calls per IP per minute; 90 s timeout; account concurrency 10.
- **Drills:** 30 parallel questions gave 10 answered, 17 × 503 and 3 × 429. A KB rollback went live in 152 s. 16 simultaneous S3 events produced exactly 1 build.
- **Tests:** 66, no network.

## 12. What I'd do differently

- **Request the Lambda concurrency quota on day one.** New accounts get 10. That blocked reserved concurrency and caused the bare 500s I found in the drill.
- **Alarm on handled errors from the start.** An OpenAI outage returns HTTP 200 with an `error` event, so no AWS metric sees it. A log metric filter costs $0.30 a month, and I skipped it.
- **Put a deadline on the streaming path too.** `/ask` has an 80 s `wait_for`; the stream relies only on the 90 s Lambda timeout.
- **Do the privacy pass on logs, not just tables.** I kept IPs out of DynamoDB but left raw source IPs in the access-log format.
- **Use short-lived operator credentials from the start**, not a long-lived access key.

## 13. Interview cheat sheet

- 135 chunks don't need a vector database: cold start went from ~26 s to ~3 s.
- REST API response streaming + Lambda Web Adapter keeps token streaming on serverless.
- A deploy never moves traffic; only a smoke-tested version gets `live`.
- Knowledge-base updates are event-driven, with a compare-and-swap pointer.
- No keys in the app or CI: IAM roles, SSM, GitHub OIDC.

**Q: Why not the cheaper HTTP API?** It buffers responses, which breaks streaming.

**Q: How do you stop a bot running up the bill?** Throttles, per-IP limits, a $5 AWS budget alarm and a $10 hard limit on the OpenAI project.

**Q: What if two index builds race?** Each writes the pointer with `If-Match`, so one wins and the other stands down. A drill with 16 simultaneous events confirmed it.

### More interview questions

**Q: Have you used CDK? How does it compare to Terraform?** Not yet; my IaC is Terraform, and this whole stack is one Terraform root module. The concepts carry over: constructs are like modules, `cdk diff` is like `plan`, and CloudFormation holds the state instead of my S3 backend. I'd start by porting `storage.tf` to CDK.

**Q: How do you keep the secret out of Terraform state?** Terraform never sets the value. `set_secrets.py` writes it to SSM, and Terraform only knows the parameter name and ARN for IAM.

**Q: What stops a pull request from deploying?** The plan role's OIDC trust allows PRs, but it's `ReadOnlyAccess` with explicit Denies on the key and documents. The deploy role trusts only the `production` environment subject, and that environment needs a reviewer.

**Q: Why fail open when DynamoDB is down?** Availability matters more than a perfect limiter for an onboarding bot. Concurrency, the budget and the OpenAI cap still bound spend.

**Q: Why an alias and a smoke test instead of a CodeDeploy canary?** At this traffic a 10% canary would see almost no requests. Invoking the exact new version with a real streamed answer is a deterministic gate, and rollback is one alias update.

**Q: How did you get the cold start down?** I removed Chroma, LlamaIndex and onnxruntime, shipped an arm64 zip, and load a ~1 MB index from S3. No provisioned concurrency needed.
**Q: Where does user data go?** Everything stays in Singapore except the question and the retrieved excerpts, which go to OpenAI to generate the answer.

**Q: How does a 60 s answer get past API Gateway's 29 s limit?** In STREAM mode the integration timeout can go up to 15 minutes. I set it to 90 s to match Lambda.
## Whiteboard version

_Diagram: `prod-architectures.drawio`, page "Debbie-Simplified" · 9 boxes · about 3 minutes to draw_

**Drawing order**
1. A stick figure on the left: "Chapter officers, browser".
2. A **Vercel** box above it, "static React app". Arrow **1 HTTPS** from the user to it.
3. A big rectangle for the provider: "AWS · Singapore · serverless, no VPC".
4. An **API Gateway** box, "REST, streaming". A two-way arrow **2 stream** from the user to it.
5. A **Lambda (FastAPI)** box, "RAG answers". A two-way arrow **3 invoke**.
6. Two cylinders under the Lambda. **DynamoDB** "rate limits + feedback" gets arrow **4 limit**; **S3** "docs + index versions" gets arrow **5 index**.
7. An external column on the right with an **OpenAI** box, "embeddings + answers". Arrow **6 HTTPS**.
8. A **Lambda indexer** box next to S3, with green arrows: **A1 event** (S3 → indexer), **A2 embed** (to OpenAI), **A3 write** (back to S3).
9. A **GitHub Actions** box bottom-left. One dashed arrow, **OIDC deploy**, into the AWS boundary.
10. Four sticky notes: security (left), reliability, cost, and next at 10× (along the bottom).

**60-second narration**
> "Debbie answers DEVCON chapter officers' onboarding questions from 15 internal documents, with citations. (1) The React app is static on Vercel. (2) The browser opens a streaming request to API Gateway in Singapore. I used the REST API because HTTP APIs buffer, and I need tokens to stream. (3) API Gateway invokes a Lambda running FastAPI. (4) It checks a per-IP rate limit in DynamoDB. (5) On a cold start it loads the index from S3 into memory. It's only 135 chunks, so retrieval is a NumPy matrix product instead of a vector database. (6) Then it calls OpenAI to embed the question and stream a cited answer back through the same path. When someone uploads a document, S3 fires an event, an indexer Lambda embeds it and writes a new index version, and the API picks it up within five minutes. Everything is Terraform, deployed from GitHub Actions through OIDC with an approval step, so there are no AWS keys anywhere. It costs about zero when idle."

**Likely follow-up questions**
- **Security: "The chat is public. How do you stop abuse and protect the OpenAI key?"** API Gateway throttles at 5 rps, DynamoDB enforces a per-IP limit keyed on API Gateway's source IP (hashed), and the OpenAI project has a $10 hard cap. The key is an SSM SecureString that only the function roles can read, and it never enters Terraform state.
- **Reliability: "What happens if you deploy a broken build or upload a bad document?"** A deploy publishes a new Lambda version, but traffic only moves after a smoke test passes a real streamed answer. In a drill, a build that crashed on import never served. The indexer refuses invalid input and leaves the live index pointer unchanged, and rollback is one pointer write.
- **Scale/cost: "Why Lambda and no vector database, and what changes at 10×?"** At 135 chunks, a vector DB was pure overhead. Dropping it took cold start from about 26 s to about 3 s, and Lambda costs nothing when idle. At 10×, tokens are the cost, not AWS, so first I'd cache repeated answers in DynamoDB.

**What I left out on purpose:** SSM Parameter Store, the per-function IAM roles and the read-only vs approval-gated CI roles, CloudWatch alarms + SNS + the $5 budget, X-Ray, the Terraform state bucket, Lambda Web Adapter, the `live` alias and `release.py` gate, the conditional (If-Match) index pointer, hybrid BM25 retrieval and the confidence gate, the 503/429 gateway responses, Vercel's own deploy, and the eval harness.
