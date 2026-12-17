# Audit and Evidence

[← Back to project overview](../README.md) · [← Phase 3: Leaver](../03-Leaver/README.md)

## Why Audit Evidence Matters

In IAM, making a change correctly is only half the job. The other half is being able to **prove** it: who made the change, what changed, when it happened, and whether it worked. Auditors, security teams, and compliance requirements (especially in healthcare) depend on this evidence.

Throughout this project, **every change was recorded automatically** by Microsoft Entra ID in two places:

| Log | What it records | Answers the question |
|---|---|---|
| **Audit logs** | Administrative changes to users, groups, and settings | *What did the administrator change?* |
| **Sign-in logs** | Every authentication attempt, successful or failed | *Did the user's access actually work, or get blocked?* |

Together, they create an **audit trail** that ties each lifecycle phase back to its approved HR request.

## Audit Trail Across the Lifecycle

| Phase | Approved request | Change made | Evidence |
|---|---|---|---|
| **Joiner** | HR onboarding request | Account created, groups assigned, password change and MFA required | Account properties, group memberships, first sign-in screenshots |
| **Mover** | HR transfer request | Department and job title updated, SG_Nursing removed, SG_Finance added | Audit log: **Update user**, **Remove member from group**, **Add member to group** |
| **Leaver** | HR offboarding request | Account disabled, sessions revoked, all groups removed | Audit log: **Update user**, **Update StsRefreshTokenValidFrom**, **Remove member from group**; sign-in log: **Failure** |

## 1. Audit Logs

### Mover: group membership changes

During the transfer, the audit log recorded the **GroupManagement** activity: **Remove member from group** (SG_Nursing) and **Add member to group** (SG_Finance), each with a status of **Success**.

![Mover audit log: group membership changes](images/01-mover-audit-log-groups.png)

### Mover: attribute changes, with old and new values

Filtering to **UserManagement** showed the **Update user** entry at **12/17/26, 5:00:44 AM**. Its **Modified Properties** tab recorded the exact before-and-after values:

| Property | Old value | New value |
|---|---|---|
| Department | Nursing | Finance |
| JobTitle | Registered Nurse | Financial Support Specialist |

This is the strongest type of audit evidence: it shows not just that a change happened, but **what the value was before** and **what it became**.

![Mover audit log: Update user with Modified Properties](images/02-mover-audit-log-attributes.png)

### Leaver: offboarding changes

The audit log recorded each offboarding action as a separate entry:

| Time (12/17/26) | Category | Activity | What it represents |
|---|---|---|---|
| 5:31:23 AM | UserManagement | **Update user** | Account disabled (Account enabled set to No) |
| 5:31:23 AM | UserManagement | **Update StsRefreshTokenValidFrom** | Sign-in sessions revoked: tokens issued before this time are no longer valid |
| 5:32:53 AM | GroupManagement | **Remove member from group** | Removed from a security group |
| 5:32:53 AM | GroupManagement | **Remove member from group** | Removed from a security group |

Every entry shows a status of **Success**.

![Leaver audit log: disable, session revocation, and group removals](images/03-leaver-audit-log.png)

**Reading "Update StsRefreshTokenValidFrom":** This is how Entra ID records a session revocation. It sets a timestamp, and any refresh token issued **before** that time is rejected. It's the evidence that existing sessions were ended, not just future sign-ins blocked.

## 2. Sign-In Logs

### Leaver: blocked sign-in attempt

After offboarding, I attempted to sign in as Jasmine. The **sign-in logs** recorded the attempt:

| Field | Value |
|---|---|
| Time | 12-17T10:34:59Z (5:34:59 AM EST) |
| User | Jasmine Carter |
| Application | My Profile |
| Resource | Microsoft Graph |
| Status | **Failure** |

![Sign-in log: failed sign-in attempt for Jasmine Carter](images/04-signin-log-failure.png)

The timing lines up: the account was disabled at **5:31:23 AM**, and the sign-in attempt **3.5 minutes later** failed. The audit log proves the change was made; the sign-in log proves it **worked**.

## Key Takeaways

- **If it isn't logged, it didn't happen.** In an audit, the logs are the proof, not anyone's memory of what they did.
- **Audit logs and sign-in logs answer different questions.** One shows what an administrator changed; the other shows whether access actually worked or was blocked.
- **Modified Properties** shows old and new values, which is what auditors look for when verifying a change.
- **Every change traces back to a request.** Each phase started with an approved HR request and ended with a completion confirmation, so the full chain (request → approval → change → verification → log) is documented.
- **Logs have a retention period.** Microsoft Entra ID keeps audit and sign-in logs for a limited time (30 days on most paid plans, and less on the free tier), so organizations export them to a SIEM or storage account to keep long-term records.
