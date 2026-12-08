# SEC430-R1: Multi-tenant isolation with IAM: ABAC, session tags, and token vending machines

**Event:** AWS re:Invent 2026
**Session:** SEC430-R1
**Speakers:** Dave and Tony, AWS
**Format:** Talk with whiteboard and Q&A, about 38 min (my recording starts partway through)

## TL;DR

Use a **token vending machine (TVM)** to exchange a tenant's JWT for **tenant-scoped STS credentials**. Run it outside developer code when you can (a sidecar, or ideally at the ingress layer). Plan for **STS rate limits** with regional endpoints, caching, jitter and circuit breakers, and **prove** isolation with negative tests, policy simulation and CloudTrail session tags.

## The token vending machine: verify and assume (from the slide)

```
JWT ──► Verify ──► Tenant claim ──► AssumeRole ──► Scoped creds ──► SDK client
```

| Step | Detail |
|------|--------|
| **JWT** | From Cognito/OIDC: `Authorization: Bearer eyJhbGci…` |
| **Verify** | Against the IdP's JWKS: check `sig` · `iss` · `exp` · `aud`. **Cache** the JWKS |
| **Tenant claim** | Read from the payload: `tenant_id = "A"` |
| **AssumeRole** | STS with session tags: `TenantId = "A"` |
| **Scoped creds** | ABAC on `aws:PrincipalTag/TenantId` |
| **SDK client** | Can only reach tenant A: `getObject("tenants/A/…")` |

The slide marks the JWKS step **"Cache"** and the AssumeRole → SDK client steps **"Cache?"** with a question mark. That's the caching vs. revocation tradeoff in my notes below.

![Verify and assume](images/01-tvm-verify-and-assume.jpg)

## Part 1: Where the token vending machine should run (Dave)

Dave drew this on the whiteboard in two passes:

1. **Naive flow:** User → (JWT) → Code. The code pulls `tenantId` out of the JWT and hands it to an SDK client backed by a cache. Isolation depends on the code getting that right.
2. **With a TVM:** the JWT goes from the code into a **token vending machine**, which returns tenant-scoped credentials to the SDK client. Where that TVM box should sit is the question for the rest of this section.

| Before | After |
|---|---|
| ![Whiteboard: JWT to tenantId to SDK client](images/03-whiteboard-jwt-tenant-id-to-sdk-client.jpg) | ![Whiteboard: TVM in the path](images/04-whiteboard-tvm-in-the-path.jpg) |

*The first photo has a rainbow tint from the projector. The labels are my reading of his handwriting.*

### Option A: Inside your application code
- Fast, but your compute needs `sts:AssumeRole` permission. If the code has a bug, or an agent misbehaves, it can assume **any** tenant's role.
- Each instance has its own credentials cache, so caching is less efficient.
- ⚠️ Don't build a shared external credentials cache. That amounts to rebuilding IAM.

### Option B: Sidecar
- Good with containers. A **platform team** owns the TVM and its AssumeRole permission, not the developers.
- Without containers it becomes a standalone service, which Dave likes less.

### Option C: Ingress layer (preferred as companies grow)
- The platform handles token vending, and developers just receive **tenant-scoped credentials** with each request.
- You can wrap those credentials, for example **signed with KMS against the tenant ID**, and check them in the backend.
- **API Gateway Lambda authorizer:**
  - Can return credentials as authorizer context, and API Gateway caching helps.
  - ⚠️ **That context can show up in API Gateway access logs.** If someone turns logging on while troubleshooting, every tenant's credentials end up in the logs.
- **Inline proxy** in front of the backend: what Dave uses now. It adds a small hop and removes the logging risk.

## Delegation to downstream services

- Passing the user's JWT to the backend lets it act *as* that user, which **widens** what it can do.
- Instead, **scope the token down or exchange it** through your IdP (OAuth token exchange or **transaction tokens**).
  - Example: the user has `report` and `billing` scopes, but this service only gets `billing`.
- Keep an **audit trail of each scope-down** as calls chain from service A to B to C.

## Q&A highlights

- **Should the backend still validate the token?** It doesn't strictly need to, because the credentials only work for one tenant. Dave still checks a KMS signature against the tenant ID.
- **Expiry:** line up token and credential lifetimes at each stage so nothing serves stale credentials. Revoking the TVM credentials cuts off access even while the JWT is still valid.
- **Entitlements** (for example, only members of the legal team can see a given legal matter): you *can* build them into the TVM, but its job then grows from isolation into authorization, with more overhead and an external lookup.
- **Too many scopes:** JWTs top out around 600–900 scopes and grow request sizes. With thousands of combinations, use a **pre-token-generation hook** (for example in Cognito) to put a **hash of the user's entitlements** in the token.

## Part 2: Running it at scale (Tony)

### STS limits
- **600 requests per second per account per region**, shared across STS calls. Raising it takes a support ticket.
- ⚠️ Don't call `GetCallerIdentity` to warm up clients. It eats into the limit.

| Scenario | Load |
|----------|------|
| Steady state: 1,000 tenants × 20 instances, 15-min credentials | about 22 RPS ✅ |
| Cold start: 10,000 tenants × 20 instances all at once | about 200,000 requests ❌ **thundering herd** |

### Four fixes
1. **Regional STS endpoints.** Without them, calls default to the global endpoint in **us-east-1**: one shared limit, extra latency for faraway regions (Sydney, say), and a single point of failure. Set this in the SDK or with an environment variable.
2. **Cache by every value that could change the credentials:** tenant, role, policy hash, and user if needed. Otherwise you might hand one tenant another tenant's credentials.
3. **Add random delay (jitter) to the first fetch,** not just to refreshes. That's what breaks up the herd.
4. **Add a circuit breaker on throttling errors.**
   - There's no per-second STS metric. CloudWatch `CallCount` is per minute, which is too late.
   - Watch **throttling errors**, back off, and **make sure an alert pages someone.**

### Other notes
- STS rate limits are counted in the account where the call comes from. An audience member noted that some IAM calls count in both accounts during cross-account access.
- Controlling access inside the application (for example for database access) loses IAM's **built-in auditing.**

## Proving isolation works

### Before deploying
- **Negative tests:** tenant A tries to read tenant B's data. **Block the deployment** if any of them fail. Positive tests alone don't prove isolation.
- **IAM policy simulation** (`SimulatePrincipalPolicy`) to check policies without touching real data.

### In production
- **Session tags** (for example `tenantId`) on AssumeRole. Query CloudTrail by principal tag to show auditors who accessed which tenant's data (FedRAMP, for example).
- **Role session name** = `tenantId-requestId` (or user ID) to trace a single request.
- **Source identity** stays the same across chained roles, so you can follow a request across services.

## Key takeaways (from the slide)

1. **Enforce isolation with IAM, don't filter it in code.**
2. **One ABAC policy serves every tenant:** `${aws:PrincipalTag/TenantId}`
3. **Put the tenant ID in the resource:** key prefix, namespace, tag, or secret name.
4. **Vend tenant-scoped credentials at runtime from the JWT;** cache, jitter, plan for STS limits.
5. **Prove it:** negative tests in CI, session tags in CloudTrail in production.

![Takeaways and resources](images/02-takeaways-and-resources.jpg)

## Resources mentioned

From the QR codes on the takeaways slide (search these titles, since I can't decode the QR codes from the photo):
- **Agentic runtime isolation:** sample, aws-samples on GitHub *(link not found yet)*
- **Agentic AI delegation patterns:** article, AWS Builder Center: https://builder.aws.com/content/3HBLL1UuIpyzPENldeTfjYjvGQj/agentic-ai-delegation-patterns
- **Tenant isolation that holds when your code is wrong:** article, AWS Builder Center *(link not found yet)*
- **Data for SaaS patterns:** samples, aws-samples on GitHub: https://github.com/aws-samples/data-for-saas-patterns

Also mentioned:
- A companion blog post covering the same material, and the session slides (to be posted)
- A related hands-on lab and workshop (EKS to AgentCore) that uses pre-token generation; the session code was hard to make out

## Photos

Photos are embedded in the sections above:

1. [Verify and assume](images/01-tvm-verify-and-assume.jpg)
2. [Takeaways and resources](images/02-takeaways-and-resources.jpg)
3. [Whiteboard: JWT → tenantId → SDK client](images/03-whiteboard-jwt-tenant-id-to-sdk-client.jpg)
4. [Whiteboard: TVM in the path](images/04-whiteboard-tvm-in-the-path.jpg)

## My notes

From my notes during the talk:

- **With tokens, should you cache credentials?** Caching is the main fix for STS performance, but it works against **rapidly revoking permissions**. Revocation only takes effect when the cached credentials expire or are dropped. Short lifetimes (the talk used 15 minutes) are the compromise.
- **You can do the AssumeRole call on the tags to refresh credentials.** Re-calling AssumeRole with the same session tags (tenant, user, agent) gets fresh credentials scoped the same way, so refresh never widens access.

---
*From my own recording via automatic transcription. Confirm STS limits and API names in the AWS docs.*

---
Policy examples from this session are collected in [policy-examples](../policy-examples/README.md).
