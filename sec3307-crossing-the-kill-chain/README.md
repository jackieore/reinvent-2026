# SEC3307: Crossing the Kill Chain: Detection and Response When Attackers Pivot Between Clouds

**Event:** AWS re:Invent 2026
**Session:** SEC3307
**Speakers:** _TODO_ (two presenters, one in a shark hat 🦈)

> **Status: partial.** No recording for this session. Notes come from slide photos and my shorthand notes taken on my phone during the talk.

## TL;DR

Attackers increasingly start in one cloud and pivot into AWS through the **seam** between them: federated identity, network connectivity, and stored credentials. Each cloud's own tools see only a harmless-looking signal. Detection means **correlating events across clouds** to find the pivot and scope the response. Response means **network containment** (security groups, black-hole routes), **rotating secrets**, and asking **"what else did it touch?"**, including for AI workloads, which carry their own identities.

## Identity is still the battleground

- **80% of incidents trace back to cloud identity compromise.**
- Source cited on the slide: Field Effect, *2026 Cyber Threat Outlook* (March 2026).

![Identity is still the battleground](images/02-identity-is-still-the-battleground.jpg)

## Why single-cloud tools miss it

**Each cloud sees a signal. The full attack crosses both.**

| Cloud A (origin) sees | AWS sees |
|---|---|
| A user signs in, a workload accesses a secret, or traffic leaves over an approved path | AWS issues a role session, accepts traffic from an allowed network, or processes an authorized API call |

**The seam** between the two clouds:
- **Federated identity:** for example, workload identity federation from Cloud A into an AWS role
- **Network connectivity:** for example, VPN or interconnect paths between clouds
- **Stored credentials:** for example, AWS keys kept in Cloud A's secret store

Each event looks legitimate on its own. Only by **correlating events across both clouds** can you spot the pivot and **scope the response**.

![Each cloud sees a signal](images/01-each-cloud-sees-a-signal.jpg)

## Attack path 1: a compromised workload uses a trusted private path

| Step | Where | What happens |
|------|-------|--------------|
| 1. **Compromise a workload** | Cloud A | Attacker gains execution inside an allowed workload or network segment |
| 2. **Follow the private path** | The seam | VPN, ExpressRoute/Direct Connect, or transit routing reaches AWS private CIDRs |
| 3. **Reach a private service** | AWS | Internal API, cluster service, database, or operational endpoint |
| 4. **Exploit a trust gap** | AWS | Broad network trust, weak service auth, exposed admin endpoint, or shared secret |

The lesson: **a private network path is not authentication.** Anything reachable over the interconnect has to authenticate callers itself.

![A compromised workload uses a trusted private path](images/04-compromised-workload-private-path.jpg)

### Detect: correlate workload and network activity

| Signal | Where it shows up | Catches |
|--------|-------------------|---------|
| **The source:** a compromised workload, or a first-time private-path connection | Cloud A runtime/EDR, Kubernetes audit, DNS and flow logs | The start of the pivot |
| **The destination:** access to a sensitive AWS private service | AWS VPC or Transit Gateway flow logs, ALB/API/application logs, EKS audit logs | The AWS half of the sequence |

Neither half alone is enough. Detection means **joining Cloud A's telemetry with AWS's** on the same timeline.

![Detect: correlate workload and network activity](images/05-detect-correlate-workload-network.jpg)

## Attack path 2: forging a trusted login

From my notes: *"Private signing"* and *"Forging a login that the other cloud trusts."*

- If an attacker steals an identity provider's **private signing key** in Cloud A, they can **forge a login (SAML assertion or OIDC token) that AWS trusts** through federation. No password or MFA is needed.
- To AWS this looks like an ordinary, authorized federated role session. That's exactly the seam problem above.

## Prepare: protect and monitor every trust anchor

| # | Control |
|---|---------|
| 01 | **Harden the signing key:** make it non-exportable (HSM) |
| 02 | **Lock down the IdP admin plane:** fewest admins, phishing-resistant MFA |
| 03 | **Govern changes** to AWS application assignments, group membership, claims, and **IAM Identity Center permission-set assignments** |
| 04 | **Maintain an approved federation baseline:** monitor changes to IdPs, signing certificates, assignments, and role trusts |

This slide is about IAM Identity Center and private signing keys. The signing key is the trust anchor; if it can be exported, an attacker can forge logins.

![Prepare: protect and monitor every trust anchor](images/03-prepare-protect-trust-anchors.jpg)

## Prepare: remove static keys and limit AI access

| # | Control |
|---|---------|
| 01 | **Replace static keys in Cloud A with short-lived workload federation** |
| 02 | **Limit model invocation by identity, model and Region** |

This lines up with my "stored credentials" seam and "AI carries its own identity" notes. Bedrock invocation should be scoped like any other privileged action.

![Prepare: remove static keys and limit AI access](images/06-prepare-remove-static-keys-limit-ai.jpg)

## Containment and response (from my notes)

**Network containment**
- **Attach security groups** to compromised workloads to restrict inbound and outbound connections.
- **Network controls wrap around** the affected resources.
- **Invoke routes to create black-hole routes**, cutting off traffic paths without touching the workload.
- Build toward a **zero-trust model built around workloads**, not network location.

**Credentials and blast radius**
- **Rotate the secrets** the attacker could have reached in AWS.
- Then ask **"What else did it touch?"** Trace everything the compromised identity accessed, not just the entry point.

**AI workloads**
- Attackers are **compromising LLMs and models** too.
- **AI carries its own identity.** An agent or model has its own credentials and role sessions, so investigate and contain it the way you would a compromised workload.

## Questions to ask about any multi-cloud setup

- How is federation from other clouds and IdPs into AWS (IAM Identity Center or IAM roles) configured, and who controls the signing keys?
- Can Cloud A's identity logs be joined with AWS CloudTrail `AssumeRoleWithWebIdentity` / `AssumeRoleWithSAML` events on a shared identifier?
- Which AWS credentials are stored in other clouds' secret managers, and are they long-lived?
- Do detections treat "authorized" cross-cloud role sessions as worth watching?

## Photos

Photos are embedded in the sections above:

1. [Each cloud sees a signal](images/01-each-cloud-sees-a-signal.jpg) (cropped to remove an audience member)
2. [Identity is still the battleground](images/02-identity-is-still-the-battleground.jpg)
3. [Prepare: protect and monitor every trust anchor](images/03-prepare-protect-trust-anchors.jpg) (I left out an earlier photo of the same slide with only 3 of the 4 items)
4. [A compromised workload uses a trusted private path](images/04-compromised-workload-private-path.jpg) (cropped to remove attendees)
5. [Detect: correlate workload and network activity](images/05-detect-correlate-workload-network.jpg)
6. [Prepare: remove static keys and limit AI access](images/06-prepare-remove-static-keys-limit-ai.jpg)

---
*From slide photos and my shorthand notes. The "for example" items under The seam, the signing-key explanation, and the questions are my own additions, not from the talk. Check the session recording or slides when they're published.*

---
Policy examples from this session are collected in [policy-examples](../policy-examples/README.md).
