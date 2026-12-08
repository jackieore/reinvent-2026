# SEC383-SC3: Network policy across hundreds of accounts with AWS Network Security Manager

**Event:** AWS re:Invent 2026
**Session:** SEC383-SC3
**Level:** 300 – Advanced
**Speakers:** Sr. Specialist SA Security, Amazon Web Services; Principal Product Manager, AWS

**Session description:** Once an organization grows to hundreds of accounts, managing network security policies by hand becomes a liability. AWS Network Security Manager deploys AWS WAF, AWS Shield, and soon to come AWS Network Firewall across a multi-account environment from a single policy definition. This session covers how to build defense in depth with Network Security Manager, and how to keep centralized network security manageable as you add accounts.

> **Status: partial.** No recording for this session. Notes come from seven slide photos and the live captions visible in them.

## TL;DR

**AWS Network Security Manager** is the successor to **AWS Firewall Manager**: always-on, scalable network policy across hundreds of accounts. The talk's model: many people (security, threat intel, incident response, app teams) each contribute inputs to the policy. Rules go in a deliberate order (**block the most traffic, at the lowest cost, as early as possible**). Each endpoint gets a **baseline everywhere, runtime rules by tag, and app rules where needed.**

## Firewall Manager → Network Security Manager

- **Technology:** AWS Firewall Manager / AWS Network Security Manager. Theme: **"Always on. Scalable. Security."**
- Live caption: Firewall Manager is "available today. Its successor is Network Security Manager."
- Another caption: "…be on the network. Unless I've got security."
- The service icons around the slide include EC2, VPC, CloudFront, API Gateway, Network Firewall, WAF, S3, DynamoDB, ELB, Shield and SageMaker/Bedrock. That suggests the service governs protections across many resource types. *(My reading of unlabeled icons.)*

![Firewall Manager successor](images/01-firewall-manager-successor.jpg)

![Always on, scalable security](images/02-always-on-scalable-security-icons.jpg)

## Network Security Manager resource types

| Resource | What it is |
|----------|------------|
| **Rules** | Network security configurations |
| **Templates** | Organize rules into reusable collections |
| **Policies** | Template evaluation order |
| **Scopes** | In-scope accounts and resources |
| **Deployments** | Propagate policies to scopes |

How it fits together (my reading): personas own **rules**, which are bundled into **templates**. A **policy** sets the order templates are evaluated in, which is where the WAF rule order below lives. A **scope** says which accounts and resources the policy applies to, often by tag, and a **deployment** pushes it out. Live caption: *"…together in any form, multiple rules. So traffic inspection…"*

![Network Security Manager resource types](images/05-nsm-resource-types.jpg)

## Scenario: building your security policy

Live caption: *"…succeed? You need all of these people. Each can…"* Every persona contributes a different input to the network policy:

| Persona | What they say | What they contribute |
|---------|---------------|----------------------|
| **Security Manager** | "Best practices are the basics, and we ensure we do the basics" | **Bot lists**, **suspect domains** |
| **Advanced Threat Analyst** | "I've created a custom rule to reflect some threats CISA warned about" | **JA4 list:** corporate security settings (TLS client fingerprints) |
| **Incident Response** | "Threat hunting is much easier when I can capture strange egress calls" | **Suspect egress destinations** |
| **App Dev Team 1** | "Our app needs these users to access us and these tools to maintain the system" | **App 1 ACL** |
| DBA, Storage Admin, Web Designer | — | Also stakeholders; the Web Designer was highlighted in red on the slide |

The point: one central team can't write good policy alone. The tool has to let each group own its piece safely.

![Scenario personas](images/03-scenario-personas.jpg)

![Scenario personas with their policy inputs](images/04-scenario-personas-policy-inputs.jpg)

## Recommended AWS WAF rule order

**Principle: block the most traffic, at the lowest cost, as early as possible.**

| Tier | # | Rule | Action |
|------|---|------|--------|
| **1 Anti-DDoS** | 1 | Anti-DDoS AMR | Block \| Challenge |
| **2 Cheap, broad filters** | 2 | IP allow lists | Allow |
| | 3 | IP block lists | Block |
| | 4 | Geo blocking | Block |
| | 5 | Rate-based (blanket) | Block |
| | 6 | Rate-based (scoped) | Block |
| | 7 | IP reputation, anonymous IP | Block |
| **3 Free managed rules** | 8 | Core Rule Set (CRS), Known Bad Inputs | Block |
| | 9 | Use-case AMRs | Block |
| **4 Your customizations** | 10 | False-positive exceptions, app rules | Block |
| **5 Paid rules last** | 11 | Partner rules | Block |
| | 12 | Bot Control | Block \| Challenge \| Captcha |
| | 13 | Fraud (ATP, ACFP) | Block \| Challenge \| Captcha |

Why: cheap checks (IP lists, geo, rate limits) remove the most traffic before expensive inspection runs. Paid, per-request-priced rules (Bot Control, ATP/ACFP) only see what survives. *AMR = AWS Managed Rules; ATP = Account Takeover Prevention; ACFP = Account Creation Fraud Prevention.* The slide had a QR code, probably linking to a guide; I can't decode it from the photo.

![Recommended AWS WAF rule order](images/06-recommended-waf-rule-order.jpg)

## What each endpoint actually gets

**Baseline everywhere, runtime rules by tag, app rules where needed.**

| Priority | Rule | CloudFront \| Storefront | ALB \| Team A app | API Gateway \| Payments API | ALB \| Internal admin |
|---|---|:-:|:-:|:-:|:-:|
| 100 | Common Rule Set **(count)** | 🔴 | 🔴 | 🔴 | 🔴 |
| 105 | IP reputation | 🔴 | 🔴 | 🔴 | 🔴 |
| 107 | PHP rule set | ⚫ | ⚫ | | |
| 110 | Linux OS rule set | | ⚫ | ⚫ | ⚫ |
| 1000 | Team A app rule | | 🟢 | | |
| 9500 | Common Rule Set: **block with exceptions** | 🔴 | 🔴 | 🔴 | 🔴 |

🔴 baseline, all endpoints · ⚫ applied by tag (runtime or OS) · 🟢 app-specific · blank = not in scope

Patterns worth copying:
- **The Common Rule Set appears twice.** It runs in **count** mode early (priority 100) for visibility and labels, then in **block mode with exceptions** at the end (priority 9500), after app rules have had a chance to allow known-good traffic.
- **Runtime rules are attached by tag** (PHP, Linux OS), not configured per endpoint. Tag the resource and the right rules follow.
- Live caption fragment: *"multiple exceptions… 9000 or so unique…"*, probably the scale of exceptions this approach replaces.

![What each endpoint actually gets](images/07-what-each-endpoint-gets.jpg)

## Photos

Photos are embedded in the sections above:

1. [Firewall Manager successor](images/01-firewall-manager-successor.jpg)
2. [Always on, scalable security](images/02-always-on-scalable-security-icons.jpg)
3. [Scenario personas](images/03-scenario-personas.jpg)
4. [Scenario personas with policy inputs](images/04-scenario-personas-policy-inputs.jpg)
5. [Network Security Manager resource types](images/05-nsm-resource-types.jpg)
6. [Recommended AWS WAF rule order](images/06-recommended-waf-rule-order.jpg)
7. [What each endpoint actually gets](images/07-what-each-endpoint-gets.jpg)

---
*From slide photos and visible captions only. The explanations of why the rule order works, the CRS count-then-block pattern, how the resource types fit together, and the acronym expansions are my own additions.*
