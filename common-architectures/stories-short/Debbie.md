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

## 3. Key decisions and trade-offs

- **REST API + Lambda.** *Context:* on Cloud Run, the first token after idle took 32.9 s. *Options:* Fargate + ALB (~$25–35 a month, paid while idle), HTTP API, or REST API. *Chose* the REST API because HTTP APIs buffer responses. *Cost:* I had to raise the 29 s timeout, which otherwise silently cuts streams.
- **No vector database.** 135 chunks fit in one NumPy matrix product. Installed packages dropped from 159 to 25 and cold start fell to about 3 s, with identical retrieval. *Cost:* this won't hold for a large corpus.
- **No VPC.** The functions only call public endpoints, and a NAT Gateway would cost ~$32 a month for no security gain. *Cost:* access is controlled by IAM and TLS, not the network.
- **One region.** ap-southeast-1 is closest to the users, and its managed services already span AZs. *Cost:* a regional outage means downtime.
- **Kept gpt-4o-mini.** GPT-6 Luna was 34% cheaper but scored 70–80% faithfulness against a 90% gate.

## 4. Security

The chat is anonymous, so security is layered abuse control:
- API Gateway throttles at 5 rps.
- Per-IP limits in DynamoDB hash the IP, which comes from API Gateway's `sourceIp` rather than `X-Forwarded-For`.
- Reserved concurrency becomes the hard ceiling now that the account quota is raised (5 for the API, planned).
- OpenAI has a $10 hard project limit.

The OpenAI key is an SSM SecureString written by a script, so it never enters Terraform state. Function roles are scoped to single prefixes and actions. CI holds no AWS keys. PR plans use a read-only role that is explicitly denied the key and the documents. Apply only works from the approval-gated `production` environment. The bucket is private, encrypted and TLS-only. For the Data Privacy Act, feedback stores no IP, and rate-limit keys hold only a hashed IP that expires within minutes. **Next:** a WAF rule, no long-lived key for my local Terraform runs, removing the last legacy credential from the old Drive integration, and alarming on handled OpenAI errors.

## 5. Reliability and operations

`terraform apply` publishes a new Lambda version without moving traffic. `release.py` smoke-tests that exact version with a real streamed answer, and only then moves `live`. Rollback is one command for code, one pointer write for the index, and `vercel rollback` for the web app. Six alarms and a $5 budget send email through SNS. S3 keeps 30 days of object versions and the last 10 index versions. Failure modes:
- Overload returns 503 or 429 with Retry-After.
- If DynamoDB is down, the limiter lets requests through.
- An OpenAI failure becomes a stream `error` event.
- A bad document is refused and the live index stays.

## 6. How I approached problems

**Throttles looked like crashes.** In a 30-question load drill, 20 requests got a bare `500` with no CORS headers. The access logs showed API Gateway generated those errors itself when Lambda hit the account's 10-concurrency quota, so FastAPI's CORS never ran. I mapped gateway responses to 503 + Retry-After and 429, both with CORS. On the re-run every rejection was readable.

**Lost source documents.** We lost Google Drive access. Each chunk in the old Chroma store was a verbatim slice with character offsets, so I stitched the chunks back together by offset. That rebuilt 11 of the 15 documents byte for byte. Then I re-embedded everything offline.

## 7. What I'd do at 10× scale

At 10× the limits are concurrency and tokens, not AWS cost. I would:
- Size reserved concurrency from real traffic (the quota is already raised to 1,000).
- Put CloudFront + WAF on a custom domain.
- Cache repeated answers in DynamoDB.
- Add Bedrock as a fallback provider.
- Move to a managed vector index only once the corpus outgrows memory.

## 8. Interview cheat sheet

- 135 chunks don't need a vector database: cold start went from ~26 s to ~3 s.
- REST API response streaming + Lambda Web Adapter keeps token streaming on serverless.
- A deploy never moves traffic; only a smoke-tested version gets `live`.
- Knowledge-base updates are event-driven, with a compare-and-swap pointer.
- No keys in the app or CI: IAM roles, SSM, GitHub OIDC.

**Q: Why not the cheaper HTTP API?** It buffers responses, which breaks streaming.

**Q: How do you stop a bot running up the bill?** Throttles, per-IP limits, a $5 AWS budget alarm and a $10 hard limit on the OpenAI project.

**Q: What if two index builds race?** Each writes the pointer with `If-Match`, so one wins and the other stands down. A drill with 16 simultaneous events confirmed it.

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

