# Phase 3: Leaver — Employee Offboarding

[← Back to project overview](../README.md) · [← Phase 2: Mover](../02-Mover/README.md)

## Scenario

Jasmine Carter, who joined as a Registered Nurse and later [transferred to Finance](../02-Mover/README.md), resigned from Evercrest Healthy. As the IAM administrator, my job was to **remove all of her access**, end any active sessions, and **keep her identity** on record as HR requested.

The Leaver phase carries the highest security risk in the lifecycle. An account that stays active after someone leaves (an **orphaned account**) can be used by the former employee or by an attacker, often without anyone noticing.

## 1. The Request

Amanda Reynolds, HR Specialist, submitted the following offboarding request:

| Field | Value |
|---|---|
| **Employee name** | Jasmine Carter |
| **Employee ID** | EH-002 |
| **Job title** | Healthcare Financial Analyst |
| **Department** | Finance |
| **Last working day** | January 29, 2027 |
| **Termination time** | 5:00 PM EST |

**Actions requested:** Disable her account, revoke active sessions, and remove all security group memberships at the specified termination time. **Retain her account and associated company data** until further notice.

![HR offboarding request](images/01-hr-offboarding-request.png)

## 2. Baseline: Access Before Offboarding

Before making any changes, I captured her current state:

| Item | Before offboarding |
|---|---|
| Account status | **Enabled** |
| Group memberships | **2** (SG_AllStaff, SG_Finance) |
| Assigned roles | 0 |
| Assigned licenses | 0 |
| Department | Finance |

![Baseline: account enabled with 2 group memberships](images/02-baseline-account-status.png)

![Baseline: job information, Finance department](images/03-baseline-job-info.png)

## 3. Leaver Process

### Step 1: Disable the account

In **Properties › Settings**, I cleared **Account enabled**. This **blocks new sign-ins** immediately.

![Account enabled setting cleared](images/04-account-disabled.png)

### Step 2: Revoke sign-in sessions

Disabling an account stops **new** sign-ins, but a user who is already signed in can keep a session alive with existing **refresh tokens**. I selected **Revoke sessions**, which invalidates her existing tokens so any active session on any device has to re-authenticate, and since the account is disabled, that re-authentication fails.

Entra ID confirmed: *"Successfully revoked sign-in sessions for Jasmine Carter,"* and her **Account status** changed to **Disabled**.

![Sessions revoked and account status Disabled](images/05-sessions-revoked.png)

**Why both steps matter:** Disabling alone leaves a gap. Revoking sessions alone lets the user sign back in. Together, they close **both** the "new sign-in" and "existing session" paths.

### Step 3: Remove all group memberships

I removed Jasmine from **SG_Finance** and **SG_AllStaff**. Entra ID confirmed: *"2 group memberships were removed,"* and her Groups page now shows **"Not a member of any groups."**

![All group memberships removed: not a member of any groups](images/06-group-memberships-removed.png)

**Why remove groups from a disabled account:** If the account were ever re-enabled, by mistake or for an investigation, it would come back with **no access** instead of everything she had on her last day. Removing entitlements prevents **residual access** and keeps the account from becoming a ready-made target.

### Step 4: Retain the identity (no deletion)

Following HR's instruction to **retain her account and associated company data**, I did **not** delete the account. The disabled identity remains in the directory.

| Option | What happens | When it's used |
|---|---|---|
| **Disable (chosen)** | Account kept, sign-in blocked, data retained | When records, data, or legal holds must be preserved |
| **Soft delete** | Account moved to Deleted users, restorable for 30 days | When the identity is no longer needed but a recovery window is wanted |
| **Permanent delete** | Account and its directory object removed for good | After retention requirements are met |

Choosing **disable instead of delete** preserves the audit trail, keeps her data available for handover or compliance needs, and allows a clean restoration if HR ever reverses the decision.

## 4. Leaver Verification

### ✅ Sign-in blocked

I attempted to sign in as Jasmine in a **private browser session**. Microsoft Entra ID blocked the sign-in with: *"Your account has been locked. Contact your support person to unlock it, then try again."*

![Sign-in attempt blocked for Jasmine Carter](images/07-signin-blocked.png)

The failed attempt was also recorded in the **sign-in logs**, and every administrative change was recorded in the **audit logs**. Both are covered in [Audit and Evidence](../04-Audit-and-Evidence/README.md).

### Access before vs. after

| Item | Before | After |
|---|---|---|
| Account status | Enabled | **Disabled** |
| Active sessions | Valid | **Revoked** |
| SG_AllStaff | ✅ Member | ❌ **Removed** |
| SG_Finance | ✅ Member | ❌ **Removed** |
| Total group memberships | 2 of 6 | **0 of 6** |
| Identity record | Present | **Retained** |

### Verification summary

| Check | Result |
|---|---|
| Account disabled (new sign-ins blocked) | ✅ Verified |
| Sign-in sessions revoked | ✅ Verified |
| All security group memberships removed (0 of 6) | ✅ Verified |
| Identity retained, not deleted, per HR | ✅ Verified |
| Sign-in attempt as the user blocked | ✅ Verified |
| Failed sign-in recorded in sign-in logs | ✅ Verified |
| Administrative changes recorded in audit logs | ✅ Verified |

**Scope note:** Verification was performed at the **directory and authentication level** in Microsoft Entra ID. In this lab environment, the security groups are not connected to individual business applications, so application-level access was not tested.

## 5. Closing the Request

I sent a completion email to HR confirming that the offboarding request was processed: account disabled, sessions revoked, all security group memberships removed, restrictions validated through authentication testing and audit log review, and the identity record retained as requested.

![Offboarding completion email to HR](images/08-completion-email.png)

**Note on timing:** HR specified a termination time of **January 29, 2027 at 5:00 PM EST**. For this lab, the changes were processed on December 17, 2026 to demonstrate the workflow. In production, offboarding would be timed to the termination time: early enough that no access remains after the employee leaves, but not before, so she can finish her last day.

## Key Takeaways

- **The Leaver phase is where a missed step hurts most.** An orphaned account is one of the most common ways attackers get in.
- **Disable and revoke sessions together.** Disabling blocks new sign-ins; revoking sessions ends the ones already in progress.
- **Remove entitlements even from disabled accounts**, so a re-enabled account doesn't come back with old access.
- **Disable vs. delete is a deliberate decision.** Retaining the identity preserves data and audit history when the business requires it.
- **Verify as the user.** A blocked sign-in attempt, backed by the sign-in log, proves offboarding worked from the outside, not just in the admin settings.

---

**Next:** [Audit and Evidence →](../04-Audit-and-Evidence/README.md)
