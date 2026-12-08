# SEC235: Demystifying AWS KMS authorization: building key policies that scale

**Event:** AWS re:Invent 2026
**Session:** SEC235
**Speakers:** Patrick (AWS, data-protection lead) and Kevin (AWS KMS product manager)
**Format:** Talk with whiteboard and Q&A, about 55 min (my recording starts partway through)

## TL;DR

KMS gives strong protection for key material, but **you** control how keys are used through key policies. Condition keys, especially **encryption context**, turn keys into a governance and data-classification tool. A new **KMS + RAM integration** lets security teams and SaaS providers publish reusable key-policy templates, so key owners stop copying and pasting JSON.

## How KMS works

- **HSMs** hold keys in plaintext only inside the HSM. They're stateless.
- **Durable storage** keeps the keys.
- The **KMS front-end fleet** does the rest: it authenticates your SigV4 signature with IAM, applies throttling, and **evaluates key policies**. No one can log into it.
- Every KMS call is logged to **CloudTrail**, backed by a **SOC 2 control**: "don't trust me, trust our auditors."

## Authentication vs. authorization

- **Authentication:** who you are (role, user, or a service like S3).
- **Authorization:** whether you're allowed to do this.
From the slide:
- **Authentication** establishes the identity of the caller.
- **Authorization** determines what the authenticated caller is permitted to do.
- **Principal:** an entity that can perform an operation.
- **Policy:** a set of statements, each describing a principal's ability to perform a set of **a**ctions on a set of **r**esources under specific **c**onditions (the **PARC** model).
- **IAM policy:** attached to an IAM principal.
- **Resource policy:** attached to an AWS resource (a KMS key policy is one).
- **Other policies:** organizational control policies (for example SCPs) and VPC endpoint policies.

SCPs add organization-wide limits (example: "no one can delete keys on a Thursday").

![Auth concepts](images/01-auth-concepts.jpg)

## Shared responsibility: the seatbelt analogy

A carmaker must install a seatbelt; wearing it is your job.

| Security **OF** the cloud (AWS) | Security **IN** the cloud (customer) |
|---|---|
| Protects the infrastructure that runs all AWS services | Responsibility depends on the services the customer chooses |
| *Example:* KMS makes sure keys never leave the HSM in plaintext | *Example:* the customer defines KMS access control policies |

![Shared responsibility model](images/02-shared-responsibility-model.jpg)

## The default key policy

- The console separates two roles:
  - **Key administrators:** change the policy, schedule deletion, and other high-impact actions.
  - **Key users:** Encrypt, Decrypt, ReEncrypt, GenerateDataKey, Describe, Sign and Verify. They can create grants **only for AWS services**.
- **Naming the account root as principal means *any principal in the account*,** not the root user. In effect the key policy hands control over to IAM policies, and both must allow the action.
- In a key policy, `"Resource": "*"` just means this key.

## Condition keys

Your best reference: the **"Actions, resources, and condition keys"** documentation page for each service. There are also **global** condition keys that work everywhere.

### Example 1: Require strong RSA padding
Put the required algorithm (for example `RSAES_OAEP_SHA_256`) in the **key policy** so the key can only ever be used that way. It's easier to reason about there than in many IAM policies.

### Example 2: Require encryption context
- **Encryption context** is a non-secret string included in symmetric encrypt calls. The same string is **required to decrypt**. It's authenticated data built into AES-GCM, and it shows up in CloudTrail.
- **Bank-database example:** an admin can't read encrypted balances but **swaps two rows**. The ATM, which can decrypt, shows the wrong balance. If each value's encryption context says "balance for Patrick," the swapped value **fails to decrypt**. This protects against confused-deputy problems.

### Example 3: Tie a key to one resource or service
- An encryption-context condition can limit a key to **one specific S3 bucket**.
- **`kms:ViaService`** limits a key to particular services (for example only EC2 and RDS).

### Why bother
Access to a key becomes a way to **classify data**. For example, if dev and prod buckets sit in the same account, separate keys keep their data apart.

## New: KMS + Resource Access Manager (RAM) policy templates

### The problem
- A key policy is one JSON document. Anyone allowed to edit it can change anything in it.
- Key owners often don't know how to scope policies down, so policies get copied and pasted from tickets and emails.
- Security teams can't set a baseline or check them.

From the announcement slide (**NEW**, **Available**): share keys across AWS accounts, within your organization or specific OUs, and with IAM roles and users, *without writing a policy*.

| # | Capability | What it means |
|---|-----------|---------------|
| 01 | **Share keys across accounts** | No JSON copy-paste; sharing is done through a RAM resource share |
| 02 | **Enforce policy org-wide** | Deploy one central key policy at scale across the organization |
| 03 | **Delegate to trusted authors** | SaaS providers and security teams own the policy |
| 04 | **Discover shared keys** | Find keys shared with your account through RAM |

![Share KMS keys through AWS RAM](images/03-share-kms-keys-through-ram.jpg)

### How it works
1. Create a **RAM resource share** containing KMS keys (and other resources).
2. Attach a **customer managed permission** (template). Templates can have **placeholder variables**, such as a value in the encryption context or an org ID, that the consumer fills in.
3. RAM writes the result into a **separate key policy namespace, `AWS_RAM`**, next to `default`.
   - See both with `ListKeyPolicies` and `GetKeyPolicy`.
   - KMS evaluates them **together**, like any combined policy. **An explicit deny wins.**

### Use cases
- **SaaS bring-your-own-key:** the provider writes one template and customers attach it. The provider can update it later without asking each customer to paste new JSON.
- **Central security baseline:** a security team publishes templates, requires their use with SCPs, and **audits** in RAM who uses which template and version.

#### Use case 2: org-wide key policy at scale (from the slide)

A security admin applies one standard key policy consistently across a very large key fleet:

| Step | What happens |
|------|--------------|
| **01 Author policy** | One org-wide customer managed permission (CMP), e.g. read-only audit access scoped by `aws:PrincipalOrgID` |
| **02 Share org-wide** | Shared to the entire AWS Organization or to specific OUs |
| **03 Enforce via SCP** | An SCP with the **new `ram:PermissionArns` condition key** allows only approved CMPs to be used |
| **04 Audit** | Audit CMP usage for out-of-compliance keys and take action |

`ram:PermissionArns` in an SCP is the preventative-guardrail piece: keys can only be shared with the security team's approved templates.

![Use case 2: org-wide key policy at scale](images/04-org-wide-key-policy-at-scale.jpg)

### Q&A details
- When a template changes, the new version applies once it's accepted. Inside your organization that can be automatic; principals outside it likely have to accept it manually.
- To change a placeholder value, you likely have to **detach the template and attach it again.**
- ⚠️ Be careful changing encryption-context values, or you **won't be able to decrypt existing data.**
- Existing key policies stay as they are. This is an extra **governance** layer, not a replacement.

## Q&A highlights

### Is RSA-2048 still OK?
- It hasn't been broken. The long-term threat is **Shor's algorithm** on a future large quantum computer.
- Most KMS keys are **symmetric AES-256-GCM**, which is quantum-safe. No rotating or re-encrypting needed for that reason.
- AWS services integrated with KMS (EBS, S3, …) **never use RSA.**
- KMS now offers **ML-KEM** and **ML-DSA** keys.
  - Replace RSA signing with **ML-DSA** (there's an AWS blog post).
  - Replace RSA encryption with **ML-KEM + HPKE** (hybrid public key encryption). A code sample was just published.
- **To block RSA keys organization-wide:** use an SCP with the **`kms:KeySpec`** condition.

### ABAC
KMS supports ABAC. You can put a tenant ID in the encryption context and combine it with other conditions. You need both the key and access to the data resource, much like two-factor authentication for data access.

### Secure defaults vs. blocking bad configurations
- An audience member wanted to change default settings, not just block bad configurations.
- AWS pointed to SCPs, **RCPs**, and features like S3 Block Public Access and VPC Block Public Access, and asked customers to push their account teams. **Customer requests drive the roadmap.**
- Patrick's favorite pattern, **AWS Service Catalog:**
  - Define approved products, for example an S3 bucket that *always* uses KMS encryption, where users set only the name.
  - Users' IAM permissions only allow launching Service Catalog products.
  - Secure defaults are enforced outside the raw API. He said this is stronger than condition keys alone.

## Key takeaways

1. KMS protects the key material; **you** own key-policy decisions.
2. The default key policy hands control to IAM. Know what "account root as principal" means.
3. Condition keys (encryption context, `kms:ViaService`, `kms:KeySpec`) make keys a governance and classification tool.
4. **KMS + RAM templates** separate writing a policy from using it: baselines you can enforce, audit and update.
5. Post-quantum: AES-256-GCM is fine. Plan to move RSA use to ML-DSA and ML-KEM/HPKE, and use SCPs to block new RSA keys if you want.

## Photos

Photos are embedded in the sections above:

1. [Auth concepts](images/01-auth-concepts.jpg)
2. [Shared responsibility model](images/02-shared-responsibility-model.jpg)
3. [Share KMS keys through AWS RAM](images/03-share-kms-keys-through-ram.jpg)
4. [Use case 2: org-wide key policy at scale](images/04-org-wide-key-policy-at-scale.jpg)

---
*From my own recording via automatic transcription. Confirm API names and condition keys in the KMS and RAM docs.*

---
Policy examples from this session are collected in [policy-examples](../policy-examples/README.md).
