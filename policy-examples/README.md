# Policy examples from re:Invent 2026

IAM, SCP, trust and key policy examples gathered from the sessions in this folder.

> **Read this first.** There are two kinds of example here:
> - 📸 **From the slides:** transcribed from my photos of the slides. They are the presenters' examples, and typos from my transcription are possible.
> - 🛠️ **Reconstructed:** the speakers *described* the pattern but I didn't photograph a policy, so I wrote these myself to illustrate it.
>
> Account `111122223333`, bucket names, model IDs and role names are placeholders. **Test everything** with IAM Access Analyzer policy validation and `simulate-principal-policy`, plus a negative test, before using it anywhere real.

| # | Example | Type | Source | Kind |
|---|---------|------|--------|------|
| 1 | [Trust policy for tenant roles with session tags](#1-trust-policy-for-tenant-roles-with-session-tags) | Role trust policy | SEC430 | 🛠️ |
| 2 | [One ABAC policy for every tenant (S3 prefix)](#2-one-abac-policy-for-every-tenant-s3-prefix) | Identity policy | SEC430 | 🛠️ |
| 3 | [AgentCore Memory: WriteEvents](#3-agentcore-memory-writeevents) | Identity policy | SEC429 | 📸 |
| 4 | [AgentCore Memory: LongTerm](#4-agentcore-memory-longterm) | Identity policy | SEC429 | 📸 |
| 5 | [AgentCore Memory: short-term reads](#5-agentcore-memory-short-term-reads) | Identity policy | SEC429 | 🛠️ |
| 6 | [KMS key limited to one S3 bucket](#6-kms-key-limited-to-one-s3-bucket) | Key policy statement | SEC235 | 🛠️ |
| 7 | [KMS ABAC with a tenant ID in the encryption context](#7-kms-abac-with-a-tenant-id-in-the-encryption-context) | Identity policy | SEC235 | 🛠️ |
| 8 | [SCP: block new RSA KMS keys](#8-scp-block-new-rsa-kms-keys) | SCP | SEC235 / SEC204 | 🛠️ |
| 9 | [SCP: only approved RAM permissions for key sharing](#9-scp-only-approved-ram-permissions-for-key-sharing) | SCP | SEC235 | 🛠️ |
| 10 | [Workload federation instead of static keys](#10-workload-federation-instead-of-static-keys) | Role trust policy | SEC3307 | 🛠️ |
| 11 | [Limit model invocation by identity, model and Region](#11-limit-model-invocation-by-identity-model-and-region) | Identity policy | SEC3307 | 🛠️ |

---

## 1. Trust policy for tenant roles with session tags

🛠️ **Reconstructed** · [SEC430](../sec430-multi-tenant-isolation-iam/README.md)

Only the token vending machine (TVM) role may assume the shared tenant role, and it **must** pass a `TenantId` session tag. `sts:TagSession` is required for session tags, and `sts:SetSourceIdentity` lets the TVM stamp `tenantId-requestId` for CloudTrail.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowTvmWithTenantTag",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:role/token-vending-machine" },
      "Action": ["sts:AssumeRole", "sts:TagSession", "sts:SetSourceIdentity"],
      "Condition": {
        "StringLike": { "aws:RequestTag/TenantId": "?*" },
        "ForAllValues:StringEquals": { "aws:TagKeys": ["TenantId"] }
      }
    }
  ]
}
```

- `"?*"` requires a non-empty value. `ForAllValues` on `aws:TagKeys` stops the caller from adding other tags.
- Per the talk: only the TVM should hold this permission. If application code can assume the role, a bug can assume *any* tenant.

## 2. One ABAC policy for every tenant (S3 prefix)

🛠️ **Reconstructed** · [SEC430](../sec430-multi-tenant-isolation-iam/README.md). This matches the slide's `getObject("tenants/A/…")`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TenantObjects",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::example-saas-data/tenants/${aws:PrincipalTag/TenantId}/*"
    },
    {
      "Sid": "TenantListing",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-saas-data",
      "Condition": {
        "StringLike": { "s3:prefix": "tenants/${aws:PrincipalTag/TenantId}/*" }
      }
    }
  ]
}
```

The same idea works for other services: DynamoDB `dynamodb:LeadingKeys`, Secrets Manager names like `tenants/${aws:PrincipalTag/TenantId}/*`, and resource tags via `aws:ResourceTag/TenantId`.

## 3. AgentCore Memory: WriteEvents

📸 **From the slides** · [SEC429](../sec429-agentcore-memory-tenant-isolation/README.md)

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

## 4. AgentCore Memory: LongTerm

📸 **From the slides** · [SEC429](../sec429-agentcore-memory-tenant-isolation/README.md)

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

## 5. AgentCore Memory: short-term reads

🛠️ **Reconstructed** · [SEC429](../sec429-agentcore-memory-tenant-isolation/README.md). The talk said the policy has a third statement but I didn't photograph it. This follows the condition-key table from the slides.

```json
{
  "Sid": "ShortTermReads",
  "Effect": "Allow",
  "Action": [
    "bedrock-agentcore:ListEvents",
    "bedrock-agentcore:GetEvent",
    "bedrock-agentcore:DeleteEvent"
  ],
  "Resource": "arn:aws:bedrock-agentcore:*:111122223333:memory/PetStore*",
  "Condition": {
    "StringEquals": {
      "bedrock-agentcore:actorId": "${aws:PrincipalTag/tenantId}:${aws:PrincipalTag/userId}"
    },
    "StringLike": {
      "bedrock-agentcore:sessionId": "${aws:PrincipalTag/agentId}-*"
    }
  }
}
```

- `ListSessions` supports only `actorId`, so put it in its own statement with only the `actorId` condition.
- **Never grant `ListActors`.** It has no scoping key and would list every tenant's actors.

## 6. KMS key limited to one S3 bucket

🛠️ **Reconstructed** · [SEC235](../sec235-kms-key-policies/README.md). This goes in a **key policy** statement.

```json
{
  "Sid": "AllowAppRoleOnlyForOneBucketViaS3",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:role/app-role" },
  "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
  "Resource": "*",
  "Condition": {
    "StringEquals": {
      "kms:ViaService": "s3.us-east-1.amazonaws.com",
      "kms:EncryptionContext:aws:s3:arn": "arn:aws:s3:::example-data-bucket"
    }
  }
}
```

- `kms:ViaService` means the key can only be used through S3, not by calling KMS directly.
- With **S3 Bucket Keys** turned on, the encryption context is the bucket ARN. Without them, it's the object ARN, so use `StringLike` with `arn:aws:s3:::example-data-bucket/*`.
- In a key policy, `"Resource": "*"` means "this key".

## 7. KMS ABAC with a tenant ID in the encryption context

🛠️ **Reconstructed** · [SEC235](../sec235-kms-key-policies/README.md). The talk compared this to two-factor authentication for data: you need the key **and** the matching tenant.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TenantScopedCrypto",
      "Effect": "Allow",
      "Action": ["kms:Encrypt", "kms:Decrypt", "kms:GenerateDataKey"],
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/*",
      "Condition": {
        "StringEquals": {
          "kms:EncryptionContext:tenantId": "${aws:PrincipalTag/TenantId}"
        }
      }
    }
  ]
}
```

The application must pass `tenantId` in the encryption context on every call. A request with a different tenant's context, or none at all, is denied.

## 8. SCP: block new RSA KMS keys

🛠️ **Reconstructed** · [SEC235](../sec235-kms-key-policies/README.md) / [SEC204](../sec204-post-quantum-readiness/README.md). This is a post-quantum guardrail: stop *new* RSA keys while you migrate to ML-DSA and ML-KEM.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNewRsaKeys",
      "Effect": "Deny",
      "Action": "kms:CreateKey",
      "Resource": "*",
      "Condition": {
        "StringLike": { "kms:KeySpec": "RSA_*" }
      }
    }
  ]
}
```

This doesn't affect existing RSA keys. Use the inventory and classification steps from CARAF (SEC204) to plan migrating those.

## 9. SCP: only approved RAM permissions for key sharing

🛠️ **Reconstructed** · [SEC235](../sec235-kms-key-policies/README.md). ⚠️ `ram:PermissionArns` is the **new** condition key announced in the talk. I'm going by the slide's description, so check the exact name and operator in the RAM docs before using this.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyApprovedKmsSharingTemplates",
      "Effect": "Deny",
      "Action": [
        "ram:CreateResourceShare",
        "ram:AssociateResourceSharePermission"
      ],
      "Resource": "*",
      "Condition": {
        "ForAnyValue:ArnNotLike": {
          "ram:PermissionArns": [
            "arn:aws:ram::111122223333:permission/ApprovedKmsReadOnlyAudit*",
            "arn:aws:ram::111122223333:permission/ApprovedKmsCrossAccountUse*"
          ]
        }
      }
    }
  ]
}
```

## 10. Workload federation instead of static keys

🛠️ **Reconstructed** · [SEC3307](../sec3307-crossing-the-kill-chain/README.md), "Replace static keys in Cloud A with short-lived workload federation". This is a trust policy that lets one specific workload identity from another cloud's OIDC issuer assume an AWS role, so there are no stored access keys to steal.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustOneCloudAWorkload",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/oidc.cloud-a.example.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "oidc.cloud-a.example.com:aud": "sts.amazonaws.com",
          "oidc.cloud-a.example.com:sub": "workload:prod/billing-exporter"
        }
      }
    }
  ]
}
```

- **Always pin both `aud` and `sub`.** Trusting the issuer alone lets *any* workload in Cloud A assume the role.
- The issuer's signing key is now a trust anchor. Protect and monitor it, per SEC3307's "Prepare" slide.

## 11. Limit model invocation by identity, model and Region

🛠️ **Reconstructed** · [SEC3307](../sec3307-crossing-the-kill-chain/README.md), "Limit model invocation by identity, model, and Region". Attach this to the specific role that needs it; that role is the *identity* part.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InvokeOnlyApprovedModelInApprovedRegion",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "arn:aws:bedrock:us-east-1::foundation-model/EXAMPLE-APPROVED-MODEL-ID",
      "Condition": {
        "StringEquals": { "aws:RequestedRegion": "us-east-1" }
      }
    }
  ]
}
```

- If you call models through **inference profiles** (cross-Region inference), you also need to allow the inference-profile ARN and each destination Region's model ARN.
- Pair this with an SCP that denies `bedrock:Invoke*` outside approved Regions, so no other role can get around it.

---
*Collected from my re:Invent 2026 notes. Reconstructed examples are my own illustrations of patterns the speakers described, not AWS-published policies.*
