# AWS re:Invent 2026: Session Notes

Personal notes from sessions I attended at AWS re:Invent 2026 (Las Vegas, December 2026). These notes are my own and are not affiliated with or endorsed by AWS.

The recaps cover cloud security, IAM, multi-tenant SaaS isolation, KMS, and security for agentic AI.

## Sessions

| Session | Title | Notes |
|---------|-------|-------|
| [SEC430-R1](sec430-multi-tenant-isolation-iam/README.md) | Multi-tenant isolation with IAM: ABAC, session tags, and token vending machines | Full recap |
| [SEC235](sec235-kms-key-policies/README.md) | Demystifying AWS KMS authorization: building key policies that scale | Full recap |
| [SEC429-R1](sec429-agentcore-memory-tenant-isolation/README.md) | Tenant-isolated agent memory: one IAM policy for AgentCore Memory | Full recap |
| [Panel](security-leadership-panel/README.md) | Security leadership panel: AI and the future of security programs (+ AWS Continuum slides) | Full recap |
| [SEC204](sec204-post-quantum-readiness/README.md) | Post-quantum readiness at scale with AWS and DXC Technology | Partial, from 3 slide photos |
| [SEC3307](sec3307-crossing-the-kill-chain/README.md) | Crossing the Kill Chain: Detection and Response When Attackers Pivot Between Clouds | From slide photos + my notes |
| [SEC383-SC3](sec383-network-security-manager/README.md) | Network policy across hundreds of accounts with AWS Network Security Manager | From 7 slide photos |
| [Policy examples](policy-examples/README.md) | 11 IAM, SCP, trust and key policy examples collected from the sessions above | 2 from slides, 9 reconstructed |

## Recurring themes

- **Enforce tenant isolation outside your code and prompts.** IAM (ABAC with session tags), Cedar policies, or a platform-owned token vending machine, never `WHERE` clauses or system-prompt instructions alone.
- **One policy for all tenants.** ABAC with session tags scales to millions of tenants without per-tenant roles.
- **Prove it.** Negative tests that block deployment, IAM policy simulation or Access Analyzer, and CloudTrail queries by principal tag.
- **Encryption context and key policies are governance tools,** not just crypto settings.
- **Preventative guardrails at the org level:** SCPs, RCPs, KMS + RAM policy templates, and Service Catalog for secure defaults.

## About these notes

- Written from my own audio recordings using automatic transcription, then summarized. Service names, API names, and condition keys were reconstructed from context, so **check the AWS documentation before relying on exact names or limits.**
- Photos in each talk's `images/` folder are my own, taken during the sessions, resized and stripped of metadata. Slide content belongs to the presenters and AWS.

## Repository layout

```
reinvent-2026/
├── README.md
├── sec430-multi-tenant-isolation-iam/
│   ├── README.md
│   └── images/
├── sec235-kms-key-policies/
│   ├── README.md
│   └── images/
├── sec429-agentcore-memory-tenant-isolation/
│   ├── README.md
│   └── images/
├── security-leadership-panel/
│   ├── README.md
│   └── images/
├── sec204-post-quantum-readiness/
│   ├── README.md
│   └── images/
├── sec3307-crossing-the-kill-chain/
│   ├── README.md
│   └── images/
├── sec383-network-security-manager/
│   ├── README.md
│   └── images/
└── policy-examples/
    └── README.md
```
