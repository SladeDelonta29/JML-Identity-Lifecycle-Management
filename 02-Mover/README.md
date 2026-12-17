# Phase 2: Mover — Internal Department Transfer

[← Back to project overview](../README.md) · [← Phase 1: Joiner](../01-Joiner/README.md)

## Scenario

Jasmine Carter, onboarded in the [Joiner phase](../01-Joiner/README.md) as a Registered Nurse, was approved for an internal transfer to the **Finance** department. As the IAM administrator, my job was to update her identity and access so that she has exactly what her **new** role requires, and **nothing left over from her old one**.

The same identity carries over. Her account, employee ID, hire date, credentials, and MFA setup stay the same. Only her role-related attributes and access change.

## 1. The Request

Amanda Reynolds, HR Specialist, submitted the following transfer request:

| Field | Value |
|---|---|
| **Employee name** | Jasmine Carter |
| **Employee ID** | EH-002 |
| **Current role** | Registered Nurse |
| **Current department** | Nursing |
| **New role** | Healthcare Financial Analyst |
| **New department** | Finance |
| **Effective date** | January 1, 2027 |

**Access requested:** Revoke Nursing department access, provision Finance department access, and retain standard employee access.

![HR department transfer request](images/01-hr-transfer-request.png)

## 2. Baseline: Access Before the Change

Before changing anything, I captured Jasmine's current state. A **baseline** proves what access existed before the change, so the before-and-after comparison is clear in an audit.

**Group memberships before:** SG_AllStaff and SG_Nursing.

![Baseline group memberships: SG_AllStaff and SG_Nursing](images/02-baseline-groups.png)

**Job information before:** Job title **Registered Nurse**, department **Nursing**.

![Baseline job information: Registered Nurse, Nursing](images/03-baseline-job-info.png)

## 3. Mover Process

### Step 1: Update identity attributes

In Jasmine's **Properties › Job Information**, I updated her role attributes and left the rest of her identity unchanged:

| Attribute | Before | After |
|---|---|---|
| Job title | Registered Nurse | Financial Support Specialist |
| Department | Nursing | **Finance** |
| Company name | Evercrest Healthy | Evercrest Healthy *(unchanged)* |
| Employee ID | EH-002 | EH-002 *(unchanged)* |
| Employee type | Full time | Full time *(unchanged)* |
| Employee hire date | Dec 17, 2026 | Dec 17, 2026 *(unchanged)* |
| Manager | Victoria Mitchell | Victoria Mitchell *(unchanged)* |

![Updated job information: Finance department](images/04-updated-job-info.png)

**Why update the attributes:** Department and job title are the source of truth that other systems and processes rely on, such as dynamic groups, access reviews, and reporting. If the attributes still said "Nursing," automated processes could keep granting Nursing access even after the groups were changed.

### Step 2: Revoke old access first

I **removed Jasmine from SG_Nursing** before granting any new access. Entra ID confirmed: *"Membership has been removed from SG_Nursing."* At this point, she held only **SG_AllStaff**.

![SG_Nursing membership removed; only SG_AllStaff remains](images/05-nursing-access-revoked.png)

**Why revoke first:** Removing old access before adding new access means there is never a moment when she holds **both** Nursing and Finance access. It also makes sure the removal step can't be forgotten once the new access is in place, which is how privilege creep usually happens.

### Step 3: Grant new access

I **added Jasmine to SG_Finance** and **kept SG_AllStaff**, since she remains an active employee.

![Final group memberships: SG_AllStaff and SG_Finance](images/06-finance-access-granted.png)

## 4. Mover Verification

### ✅ Group memberships: before vs. after

| Group | Before | After | Change |
|---|---|---|---|
| SG_AllStaff | ✅ Member | ✅ Member | Retained |
| SG_Nursing | ✅ Member | ❌ Not a member | **Revoked** |
| SG_Finance | ❌ Not a member | ✅ Member | **Granted** |
| SG_HR | ❌ | ❌ | No change |
| SG_IT | ❌ | ❌ | No change |
| SG_Marketing | ❌ | ❌ | No change |

Jasmine still holds exactly **2 of 6** security groups, now the correct two for her new role.

### ✅ Changes recorded in the audit log

I reviewed the **Microsoft Entra ID audit logs** to confirm the group changes were recorded. The log shows the **GroupManagement** activity from the transfer, including **Remove member from group** and **Add member to group** entries, each with a status of **Success**.

![Audit log showing group membership changes](images/07-audit-log.png)

The **attribute changes** were recorded too. Filtering the audit logs to the **UserManagement** category showed an **Update user** entry for Jasmine at **12/17/26, 5:00:44 AM**. Its **Modified Properties** tab records the exact before-and-after values:

| Property | Old value | New value |
|---|---|---|
| Department | Nursing | **Finance** |
| JobTitle | Registered Nurse | **Financial Support Specialist** |

This proves the changes were **saved** (not just entered in the form), and records **what** changed, **when**, and the original values, which is the evidence an auditor needs to verify a Mover change.

![Audit log Update user entry with Modified Properties: Department and JobTitle](images/07b-audit-log-attribute-change.png)

*(The audit logs are covered in more detail in [Audit and Evidence](../04-Audit-and-Evidence/README.md).)*

### Verification summary

| Check | Result |
|---|---|
| Identity preserved (same account, employee ID, hire date, MFA) | ✅ Verified |
| Department updated to Finance | ✅ Verified |
| SG_Nursing access revoked | ✅ Verified |
| SG_Finance access granted | ✅ Verified |
| SG_AllStaff (standard employee access) retained | ✅ Verified |
| No access to other departments' groups | ✅ Verified |
| Group changes recorded in the audit log | ✅ Verified |
| Attribute changes recorded in the audit log (old and new values) | ✅ Verified |

**Scope note:** Verification was performed at the **directory and security group level** in Microsoft Entra ID. In this lab environment, the security groups are not connected to real clinical or financial applications, so application-level access was not tested.

## 5. Closing the Request

I sent a completion email to HR confirming that the transfer from Nursing to Finance was complete: job title and department updated, Nursing access revoked, Finance access granted, standard employee access retained, and all changes verified, including a review of the audit logs.

![Completion email to HR](images/08-completion-email.png)

**Note on timing:** The transfer's effective date is January 1, 2027. For this lab, the changes were processed on December 17, 2026 to demonstrate the workflow. In production, a Mover change would be scheduled for the effective date. Changing access too early grants Finance access before the employee needs it, and changing it too late leaves Nursing access in place after she has left the role.

## Key Takeaways

- **The Mover phase is about removal as much as addition.** Granting new access is easy to remember; revoking old access is what prevents **privilege creep**, where users build up access from every role they've ever held.
- **Revoke before you grant**, so the user never holds both roles' access at the same time.
- **Capture a baseline.** Before-and-after evidence turns "I changed it" into something an auditor can verify.
- **Keep the identity, change the access.** A transfer updates role attributes and group memberships; it doesn't require a new account.
- **Least privilege throughout.** Removing access she no longer needs limits the **blast radius** if her account is ever compromised. A Finance analyst has no reason to hold access to nursing systems.

---

**Next:** [Phase 3: Leaver →](../03-Leaver/README.md)
