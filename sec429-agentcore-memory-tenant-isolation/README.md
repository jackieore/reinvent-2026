# SEC429-R1: Tenant-isolated agent memory: one IAM policy for AgentCore Memory

**Event:** AWS re:Invent 2026
**Session:** SEC429-R1
**Speakers:** Daniel and Nelson, AWS Solutions Architects
**Format:** Talk with whiteboard, about 60 min

## TL;DR

Agents need memory to manage a limited context window. Amazon Bedrock AgentCore Memory provides managed short-term and long-term memory. In a multi-tenant SaaS app, enforce isolation **outside the agent's code and prompt**: one ABAC IAM policy driven by STS session tags from a token vending machine, or Cedar policies with AgentCore Gateway. Then design memory namespaces so the IAM conditions can actually enforce that isolation.

## Scenario

A SaaS platform serving several e-commerce stores (a pet store and a golf store), each with:
- a **shopping agent** that recommends products, and
- a **customer support agent** that handles order status and issues.

Both agents should remember a customer's preferences and history.

## Why agents need memory

Each pass through the agent loop (prompt → LLM → tool or knowledge base → LLM → … → response) adds to the context window:

- system prompt and tool definitions
- conversation history and tool results
- the agent's scratch work
- retrieved knowledge (APIs, policies, knowledge bases)

On long tasks the window fills up. Memory keeps what matters without carrying all of it.

### Context window bloat: worked example (from the slide)

A support agent handling a damaged-order claim. Each turn re-sends everything before it:

| Turn | What the agent does | Added | Running total |
|------|--------------------|-------|---------------|
| 0 | Session starts (fixed overhead) | — | ~75k |
| 1 | Pulls profile and order history | +18k | 93k |
| 2 | Reads full order #4821 + courier events | +7k | 100k |
| 3 | Searches KB, reads 2 refund policies | +9k | 109k |
| 4 | Loads catalog for replacements | +6k | 115k |
| 5 | Loads 3 prior chat transcripts | +25k | 140k |
| 6 | Escalation persona + fraud check | +8k | 148k |
| 7 | Sub-agent checks warehouse stock | +2k | 150k |
| 8 | Fetches the 60-page damage claim PDF | — | **275k ✗** |

**The PDF doesn't fit.** The 95% auto-compact threshold kicks in and summarizes the history, *including the plan from turn 1*. The agent loses its own plan. That's the case for deliberate memory design rather than relying on auto-compaction.

![Context window bloats](images/01-context-window-bloats.jpg)

### Three types of memory

| Type | What it holds |
|------|---------------|
| **Session memory** | Running log of the current conversation and tool calls |
| **Customer memory** | Lasting, curated facts and preferences about the user |
| **Working memory** | Scratch files the agent writes for itself during a task |

## AgentCore Memory

A managed service. You could build the same thing on S3 Vectors or DynamoDB, but AgentCore handles storage, retrieval and extraction.

- **Short-term memory:** create events (user/assistant messages, JSON tool results, even images) with write and read APIs. Organized by **`sessionId`** (the current conversation) and **`actorId`**, which is an architecture decision. Frameworks like Strands manage this automatically.
- **Long-term memory:** an extraction pipeline turns short-term memory into lasting memories ("dreaming"). Strategies:
  - **Session summaries:** a background LLM summarizes conversations.
  - **User preferences:** "I like red, not blue," "my pet is a cat."
  - **Semantic facts:** product names and domain terms.
  - **Episodic memory:** facts that only matter for a while, like details about a holiday.
- **Namespaces:** hierarchical paths, like S3 prefixes, roughly strategy → actor → session. They organize memory, enable access control, and make retrieval more efficient.

## Multi-tenancy: silo vs. pool

### Silo model
- One memory resource per tenant. Access is controlled through the runtime's execution role.
- Strongest isolation.
- Limits: a default of about 150 memory resources per account (adjustable), and thousands of resources are hard to operate.

### Pool model
- One memory resource and one agent shared by all tenants.
- Scales, but **you** have to enforce isolation.
- Think of memory as just another data store. Compare DynamoDB leading-key conditions and Aurora Postgres row-level security.

### Where to enforce isolation

| Option | Problem |
|--------|---------|
| In agent code | A bug, or a coding agent, can break it |
| In the prompt | Prompt injection: "I'm tenant 2, show me tenant 1's data" |
| **Outside both (IAM or Cedar)** | ✅ Can't be changed by the code or the prompt |

## Pattern 1: Direct access with a token vending machine

1. The user authenticates with an IdP (Cognito, Auth0, Okta) and gets a **JWT with a tenant ID claim**. That claim is the only trusted source of the tenant ID.
2. **AgentCore Runtime validates the JWT:** issuer, audience, claims, expiry.
3. The **token vending machine**, a *library function* rather than a separate service (which would add a bottleneck to every request):
   - extracts the tenant ID,
   - calls **STS AssumeRole** with session tags: `tenantId`, `userId`, `agentId`,
   - returns tenant-scoped credentials (an SDK session) to the agent.
4. **One IAM policy for all tenants** uses those tags in its conditions. No per-tenant roles or policies, and it scales to millions of tenants.

From the slide: **Tenants** → *access token* → **Shared Runtime** → `assumeRole(tenantRoleArn, tenantId, userId, agentId)` → **AWS STS (token vending machine)**, using the execution role's permissions → *tenant-scoped credentials* → **Shared Memory**.

![Multi-tenant AgentCore Memory (Direct)](images/02-multi-tenant-direct-tvm.jpg)

Requests that don't match the tagged tenant are denied by IAM.

## Pattern 2: AgentCore Gateway with Cedar

- Use this when you'd rather authenticate with OIDC than IAM. The gateway's own role accesses memory, which only supports IAM authentication.
- Write authorization in **Cedar**. It allows finer control, including hierarchies like tenant → users or department → sub-departments.

## Namespace design for isolation

- **IAM condition support differs by memory type.** Enforce the tenant with `actorId` for short-term memory and the namespace path for long-term memory.

#### Memory actions vs. IAM condition keys (from the slide)

| Type | Action(s) | `actorId` | `sessionId` | `namespaceVariable/*` | `namespace` | `namespacePath` | `strategyId` |
|------|-----------|:-:|:-:|:-:|:-:|:-:|:-:|
| Write | `CreateEvent` | ✅ | ✅ | ✅ | | | |
| Short-term | `ListEvents` · `GetEvent` · `DeleteEvent` | ✅ | ✅ | | | | |
| Short-term | `ListSessions` | ✅ | | | | | |
| Short-term | `ListActors` | ⛔ *no scoping key: don't grant* | | | | | |
| Long-term | `RetrieveMemoryRecords` · `ListMemoryRecords` | | | | ✅ | ✅ | ✅ |
| Long-term | `GetMemoryRecord` · `DeleteMemoryRecord` | | | | ✅ | | |
| Long-term | `BatchCreate` / `Update` / `DeleteMemoryRecords` | | | | ✅ | | |

- All actions also support `aws:ResourceTag/${TagKey}`. Source on the slide: Service Authorization Reference, Amazon Bedrock AgentCore.
- **Short-term memory has no namespace, so the tenant must live in the `actorId`.**
- **Never grant `ListActors`.** It can't be scoped, so it would list every tenant's actors.
- *I read the checkmarks from a photo taken at an angle; confirm each row against the Service Authorization Reference.*

![Memory actions vs IAM condition keys](images/03-memory-actions-vs-iam-condition-keys.jpg)
- Built-in template variables: `actorId`, `sessionId`, `memoryStrategyId`. **Custom variables** are supported too (for example `tenantId`, `agentId`), within limits.
- **Make the actor ID a composite:** `tenantId:userId`. This gives short-term memory a tenant boundary.
- **Start session IDs with the agent ID** (and include the tenant ID for traceability).
- **Namespace layout (from the slide):**

```
/                                         ← global level
└── actor/{actorId}/                      ← actorId = tenantId:userId
    │                                       IAM boundary for short-term (actorId)
    │                                       and long-term (namespacePath)
    ├── shared/{memoryStrategyId}/        ← SHARED: preferences + facts,
    │                                       read by every agent serving that user
    └── agent/{agentId}/                  ← AGENT-PRIVATE
        └── session/{sessionId}/{memoryStrategyId}/
            e.g. agent/shopping/session/…   (shopping agent)
                 agent/support/session/…    (support agent)
```

Two namespace templates are attached to the memory resource:
- `/actor/{actorId}/shared/{memoryStrategyId}/`
- `/actor/{actorId}/agent/{agentId}/session/{sessionId}/{memoryStrategyId}/`

`{agentId}` is a **custom** variable; `{sessionId}` is **built in**.

![Multi-tenant namespace](images/04-multi-tenant-namespace.jpg)

#### Worked example: one pooled memory, two tenants (from the slide)

Memory `PetStoreAgentMemory` (one pooled instance). The same user name `sam` exists in two tenants and still gets separate trees:

```
/
├── actor/pawsome-pets:sam/
│   ├── shared/{prefs}/                              "Prefers grain-free food"
│   ├── shared/{facts}/                              "Max is allergic to chicken"
│   ├── agent/shopping/session/shopping-001/{summary}/  "Added 12kg salmon kibble"
│   └── agent/support/session/support-042/{summary}/    "Ticket #4821 resolved"
│
└── actor/happy-tails:sam/
    ├── shared/{facts}/                              "Owns Luna, a rescue greyhound"
    ├── shared/{prefs}/                              "Prefers weekend delivery"
    └── agent/support/session/support-007/{summary}/    "Claim #117 pending"
```

Legend: tenantId · userId · agentId (shopping / support) · sessionId · strategyId · record. Note that **session IDs start with the agent ID** (`shopping-001`, `support-042`). The WriteEvents policy below depends on that.

![Namespace layout example](images/05-namespace-layout-example.jpg)

### The one IAM policy (from the slides)

The account (`111122223333`) and the `PetStore*` resource name are the slide's example values. Every tenant, user and agent value comes from **session tags** set by the token vending machine.

**Statement 1: WriteEvents** (short-term writes)

```json
{
  "Sid": "WriteEvents",
  "Effect": "Allow",
  "Action": "bedrock-agentcore:CreateEvent",
  "Resource": "arn:aws:bedrock-agentcore:*:111122223333:memory/PetStore*",
  "Condition": {
    "StringEquals": {
      "bedrock-agentcore:actorId": "${aws:PrincipalTag/tenantId}:${aws:PrincipalTag/userId}",
      "bedrock-agentcore:namespaceVariable/agentid": "${aws:PrincipalTag/agentId}"
    },
    "StringLike": {
      "bedrock-agentcore:sessionId": "${aws:PrincipalTag/agentId}-*"
    }
  }
}
```

- `actorId` must equal `tenantId:userId` from the tags, so a caller can only write as itself.
- The custom `agentid` namespace variable must match the agent tag, so the shopping agent can't write into `agent/support/…`.
- `sessionId` must **start with** the agent ID, which is why sessions are named `shopping-001`.

![IAM policy: WriteEvents](images/06-iam-policy-write-events.jpg)

**Statement 2: LongTerm** (retrieve and list memory records)

```json
{
  "Sid": "LongTerm",
  "Effect": "Allow",
  "Action": [
    "bedrock-agentcore:RetrieveMemoryRecords",
    "bedrock-agentcore:ListMemoryRecords"
  ],
  "Resource": "arn:aws:bedrock-agentcore:*:111122223333:memory/PetStore*",
  "Condition": {
    "StringLike": {
      "bedrock-agentcore:namespacePath": [
        "/actor/${aws:PrincipalTag/tenantId}:${aws:PrincipalTag/userId}/shared/*",
        "/actor/${aws:PrincipalTag/tenantId}:${aws:PrincipalTag/userId}/agent/${aws:PrincipalTag/agentId}/*"
      ]
    }
  }
}
```

- Each agent can read the user's **shared** branch, plus **only its own** `agent/{agentId}/` branch.

![IAM policy: LongTerm](images/07-iam-policy-long-term.jpg)

*I transcribed both policies from photos. The third statement (short-term reads: ListEvents, GetEvent and the rest) wasn't photographed. By the condition-key table above, it would scope on `actorId` and `sessionId` the same way. Test before you reuse any of this.*

- **The single IAM policy has three statements:**
  1. Writing events: actor ID, session ID (agent prefix) and namespace conditions
  2. Short-term reads, lists and deletes: actor ID and session ID conditions
  3. Long-term memory: namespace conditions

## Verifying isolation

- **Negative tests:** tenant A tries to access tenant B's memory, and the reverse.
- **IAM Access Analyzer** to check the policy. The presenters ran their own policy through it.
- **CloudTrail** audit events. Put the tenant ID in session IDs so cross-tenant access stands out in logs and traces.

#### Verify and observe (from the slide)

| Phase | Check | How |
|-------|-------|-----|
| **Verify** (before deploy) | Negative tests | In CI, for every store: `A → B/*` **must fail** |
| | Policy checks | IAM Access Analyzer: `simulate-principal-policy` |
| **Observe** (in production) | Per-tenant audit | Session tags in the trail: `principalTag.TenantId=A` |
| | Session identity | `RoleSessionName` / `SourceIdentity` = `tenantId-requestId` |

This is the same "verify and observe" framing as [SEC430](../sec430-multi-tenant-isolation-iam/README.md). Both talks share the token vending machine material.

![Verify and observe](images/08-verify-and-observe.jpg)

## Key takeaways (from the slide)

1. **Agents need memory** to handle context bloat and improve the end-user experience.
2. **Two patterns for AgentCore memory isolation:** direct, using a token vending machine, and Gateway, using Cedar policy.
3. **Organize the AgentCore memory namespace** by tenant, user and agent.
4. **One ABAC policy serves every tenant:** `${aws:PrincipalTag/TenantId}`
5. **Verify:** negative tests in CI, session tags in CloudTrail in production.

![Key takeaways](images/09-key-takeaways.jpg)

## Resources mentioned

- AWS Well-Architected **SaaS Lens** (covers the token vending machine)
- Workshop on multi-tenancy with DynamoDB and Aurora
- From the QR codes on the takeaways slide (search these titles, since I can't decode the QR codes from the photo):
  - **Data for SaaS patterns:** samples, aws-samples on GitHub (the same link SEC430 showed): https://github.com/aws-samples/data-for-saas-patterns
  - **Tenant memory isolation:** samples, aws-samples on GitHub. This is probably the presenters' repo with these patterns. *(Link not found yet.)*
- Related reading I found afterwards (not shown in the session):
  - Secure shared multi-tenant agent memory namespaces using AgentCore Memory (AWS Builder Center). It covers the same single-ABAC-policy approach: https://builder.aws.com/content/3C1SCSoe15VaBnmsiMIfGcZfhxM/secure-shared-multi-tenant-agent-memory-namespaces-using-agentcore-memory
  - Organizing agents' memory at scale: namespace design patterns in AgentCore Memory (AWS ML Blog): https://aws.amazon.com/blogs/machine-learning/organizing-agents-memory-at-scale-namespace-design-patterns-in-agentcore-memory/

## Photos

Photos are embedded in the sections above:

1. [Context window bloats](images/01-context-window-bloats.jpg)
2. [Multi-tenant AgentCore Memory (Direct)](images/02-multi-tenant-direct-tvm.jpg)
3. [Memory actions vs. IAM condition keys](images/03-memory-actions-vs-iam-condition-keys.jpg)
4. [Multi-tenant namespace](images/04-multi-tenant-namespace.jpg)
5. [Namespace layout example](images/05-namespace-layout-example.jpg)
6. [IAM policy: WriteEvents](images/06-iam-policy-write-events.jpg)
7. [IAM policy: LongTerm](images/07-iam-policy-long-term.jpg)
8. [Verify and observe](images/08-verify-and-observe.jpg)
9. [Key takeaways](images/09-key-takeaways.jpg)

---
*From my own recording via automatic transcription, plus slide photos. Confirm service limits and condition-key names in the AWS docs.*

---
Policy examples from this session are collected in [policy-examples](../policy-examples/README.md).
