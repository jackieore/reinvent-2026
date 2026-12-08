# SEC204: Post-quantum readiness at scale with AWS and DXC Technology

**Event:** AWS re:Invent 2026
**Session:** SEC204
**Venue:** Wynn/Encore
**Speakers:** Head of Data Protection GTM, AWS; DXC Technology (names and titles not yet confirmed)
**Format:** about 18 min

**Session description:** Post-quantum migrations succeed when organizations can discover cryptographic assets, assign ownership, and continuously manage risk. Organizations are facing a rapid increase in machine identities, service identities, APIs, containers, AI workloads, and other cryptographic assets. At the same time, certificate lifetimes continue to shrink, making manual lifecycle management increasingly unsustainable. AWS and DXC Technology show how enterprise governance connects with crypto agility. See how DXC built a cryptographic asset intelligence and orchestration platform on AWS to discover and correlate assets across AWS and enterprise PKI, automate certificate lifecycles, and assess post-quantum readiness. A live proof of concept demonstrates inventory, prioritization, and continuous reassessment. Leave with an operating model aligned with NIST and CNSA 2.0 timelines.

> **Status: partial.** My audio was too faint to transcribe, so these notes come from two slide photos, the live captions visible in them, and a few phrases I could make out.

## TL;DR

For a security leader, quantum risk shows up in three places: **confidentiality**, **authenticity**, and **compliance**. Getting ready at scale starts with **knowing where your cryptography lives**, by pulling from inventory sources (CMDB, scanners, Config, CloudTrail, certificate authorities) into one place before migrating anything.

## The quantum risk: three places it shows up

| Risk | What it means |
|------|---------------|
| **Confidentiality and data risk** | *Harvest now, decrypt later*: today's encrypted data, captured now, is exposed once a large enough quantum computer exists |
| **Authenticity and integrity risk** | Forged signatures break trust in **code and identity** (code signing, certificates, tokens) |
| **Regulatory and compliance risk** | Mandates that vary by jurisdiction now **require** post-quantum cryptography (NIST standards referenced on the slide) |

Live caption: *"…they'll really start to pay attention to this."*

![Quantum risk shows up in three places](images/01-quantum-risk-three-places.jpg)

## Solution architecture

The slide showed a reference architecture for a post-quantum readiness platform. The caption read *"…for you is that it really starts with your sources."*

**Identity and users**
- Identity/SSO: Okta with MFA
- Users: browser access

**AWS cloud platform**
- Load balancer with WAF and TLS → UI service (web app) → **Orchestration (Lambda, MCP, Bedrock)**
- Storage: Aurora (SQL database), Amazon S3 (object storage)
- **Certificates: ACM and AWS Private CA**
- **Data sources: AWS Config, CloudTrail, Inspector**
- App servers as deploy targets

**External systems**
- **ServiceNow** (CMDB and ITSM)
- **Data sources:** scanners, EDR, vulnerability management

**Client on-premises**
- **On-prem CA: Microsoft ADCS**
- **Connector services** that sync and act on-premises
- App servers as deploy targets

### How I read it
- It's a **cryptographic inventory and remediation** pipeline. Sources (CMDB, scanners, EDR, Config, CloudTrail, Inspector, on-prem and cloud CAs) feed an orchestration layer.
- The orchestration layer uses **Bedrock and MCP** (an AI-driven workflow) to work out where vulnerable cryptography lives and what to do about it.
- It then acts through ServiceNow tickets and connectors that deploy to app servers, both in AWS and on-premises.
- *This is my interpretation of a diagram, not something I heard said.*

![Solution architecture](images/02-solution-architecture.jpg)

## CARAF: Crypto Agility Risk Assessment Framework

```
Inventory ──► Risk assessment ──► Classification ──► Migration plan
                                  (Critical / High / Medium / Low)
```

1. **Inventory:** find every place cryptography is used (certificates, keys, libraries, protocols).
2. **Risk assessment:** judge how exposed each use is to quantum attack.
3. **Classification:** tier the findings as Critical, High, Medium or Low. *(The slide shows four tiers; one label was washed out in my photo, and "Medium" is my guess.)*
4. **Migration plan:** sequence the replacements by tier.

The caption mentioned "recommendations and their standards around PQC," probably NIST's. The one-line step descriptions above are my reading of the box labels.

![CARAF: Crypto Agility Risk Assessment Framework](images/03-caraf-crypto-agility-framework.jpg)

## Fragments from the audio

- "You can't forget the **verify**," probably about checking that the migration actually worked.
- Wrapping the whole effort in **governance**.
- Approaching it "as a security organization."

## Related notes from other sessions

The KMS session covered post-quantum cryptography in its Q&A. See [SEC235](../sec235-kms-key-policies/README.md#is-rsa-2048-still-ok):

- **AES-256-GCM** symmetric keys are quantum-safe.
- KMS supports **ML-KEM** and **ML-DSA** keys.
- Replace RSA signing with ML-DSA, and RSA encryption with ML-KEM + HPKE.
- Use an SCP with `kms:KeySpec` to block new RSA keys.

## Photos

Photos are embedded in the sections above:

1. [Quantum risk shows up in three places](images/01-quantum-risk-three-places.jpg)
2. [Solution architecture](images/02-solution-architecture.jpg)
3. [CARAF: Crypto Agility Risk Assessment Framework](images/03-caraf-crypto-agility-framework.jpg) (cropped to the slide; audience removed)

---
*From slide photos and fragments of audio. Check the session recording or slides when they're published.*
