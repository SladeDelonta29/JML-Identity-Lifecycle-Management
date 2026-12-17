# Phase 1: Joiner — New Hire Provisioning

[← Back to project overview](../README.md)

## Scenario

Human Resources at **Evercrest Healthy** submitted an onboarding request for a new employee. As the IAM administrator, my job was to provision her identity in **Microsoft Entra ID** with exactly the access her role requires, secure her first sign-in, and confirm completion back to HR.

## 1. The Request

Amanda Reynolds, HR Specialist, submitted the following approved request:

| Field | Value |
|---|---|
| **Employee name** | Jasmine Carter |
| **Employee ID** | EH-002 |
| **Job title** | Registered Nurse |
| **Department** | Nursing |
| **Employment type** | Full-time |
| **Manager** | Victoria Mitchell |
| **Location** | Atlanta, GA |
| **Start date** | December 21, 2026 |

**Access requested:** Standard employee access and Nursing department access, with **MFA required** and a **password change at first sign-in**. The request was **approved by the hiring manager**.

![HR onboarding request for Jasmine Carter](images/01-hr-onboarding-request.png)

Before making any changes, I reviewed the request to confirm three things: the employee's details, the access her role requires, and that the request had been **approved**. Provisioning access without an approved request is a common audit finding, so approval comes first.

## 2. Joiner Process

### Step 1: Create the identity

In the **Microsoft Entra admin center**, I created a new internal user and filled in her identity and employee attributes from the HR request:

| Attribute | Value |
|---|---|
| User principal name | `jcarter@…onmicrosoft.com` |
| Display name | Jasmine Carter |
| Job title | Registered Nurse |
| Company name | Evercrest Healthy |
| Department | Nursing |
| Employee ID | EH-002 |
| Employee type | Full time |
| Office location | Atlanta, GA |
| Manager | Victoria Mitchell |
| Account enabled | Yes |

I used a **temporary password** and configured the account to **require a password change at first sign-in**, so Jasmine would be the only person who knows her permanent password.

![Create new user — review of identity and employee attributes](images/02-create-user-review.png)

**Why the attributes matter:** Fields like department, job title, and manager aren't just labels. In a mature IAM environment they drive **automation**: dynamic groups, access reviews routed to the right manager, and future Mover and Leaver workflows all depend on accurate identity data. Recording the manager also creates a clear owner for approving her access later.

### Step 2: Assign access through groups (RBAC)

Following **Role-Based Access Control (RBAC)** and the **principle of least privilege**, I assigned access through security groups instead of granting permissions directly to the user:

| Group | Purpose |
|---|---|
| **SG_AllStaff** | Standard access every employee receives |
| **SG_Nursing** | Access specific to the Nursing department |

Evercrest Healthy has **six security groups**, one for all staff and one for each department:

| Group | Jasmine a member? |
|---|---|
| SG_AllStaff | ✅ Yes |
| SG_Nursing | ✅ Yes |
| SG_Finance | ❌ No |
| SG_HR | ❌ No |
| SG_IT | ❌ No |
| SG_Marketing | ❌ No |

![All six security groups in the Evercrest Healthy tenant](images/03a-all-security-groups.png)

Her **Groups** page lists **only SG_AllStaff and SG_Nursing**: 2 of the 6 groups. Jasmine is **not a member of any other department's security group**, and no administrative roles were assigned. Her access matches exactly what the request approved.

![Jasmine Carter's group memberships: SG_AllStaff and SG_Nursing only](images/03-group-memberships.png)

**This is least privilege in practice.** Other departments, such as Finance, HR, IT, and Marketing, have their own security groups with access to their own data and systems. A Registered Nurse has no business need for that access, so she doesn't get it. If her account were ever compromised, the attacker would be limited to what a nurse can reach, not everything in the organization. Limiting access this way reduces the **blast radius** of a compromised account and keeps sensitive data, such as patient or billing records, available only to the people who need it.

**Why groups instead of direct assignment:** Access tied to groups is easier to manage, review, and remove. When Jasmine changes roles or leaves, updating her group memberships changes all related access at once, which is what makes the Mover and Leaver phases reliable.

## 3. Joiner Verification

To verify the account worked as intended, I signed in as Jasmine in a **private browser session**, so my administrator session wouldn't interfere with the test.

### ✅ Password change enforced at first sign-in

Microsoft Entra ID required her to **update her password** because it was her first sign-in, confirming the policy was applied.

![First sign-in requiring a password update](images/04-first-signin-password-change.png)

### ✅ MFA registration required

After the password change, she was prompted to **install Microsoft Authenticator** and register for multi-factor authentication before continuing. I completed the MFA registration.

![MFA registration prompt for Microsoft Authenticator](images/05-mfa-registration.png)

### ✅ Successful authentication

After completing the password change and MFA registration, she signed in successfully to her **My Account** page, which showed her correct name, job title (**Registered Nurse**), and location (**Atlanta, GA**).

![Successful sign-in to My Account as Jasmine Carter](images/06-successful-signin.png)

### Verification summary

| Check | Result |
|---|---|
| Account created with correct employee attributes | ✅ Verified |
| Assigned to SG_AllStaff and SG_Nursing only | ✅ Verified |
| Not a member of any other department's security group | ✅ Verified |
| No administrative privileges granted | ✅ Verified |
| Password change enforced at first sign-in | ✅ Verified |
| MFA registration required and completed | ✅ Verified |
| User able to sign in successfully | ✅ Verified |

## 4. Closing the Request

I sent a completion email to HR confirming that Jasmine's account was provisioned, assigned to the employee and Nursing security groups, that the first-time password change and successful sign-in were verified, and that MFA registration was complete.

![Completion email to HR](images/07-completion-email.png)

Closing the loop with the requester completes the audit trail: the request, the approval, the changes made, the verification, and the confirmation are all documented.

## Key Takeaways

- **Approval before access.** Every provisioning action should trace back to an approved request.
- **Least privilege from day one.** The user received only the two groups her role required, with no access to any other department's groups and no administrative access.
- **Group-based access (RBAC)** makes access easier to review now and easier to change during the Mover and Leaver phases.
- **Secure first sign-in.** A required password change and MFA registration protect the account from the moment it's created.
- **Verify as the user.** Testing in a private browser session proved the controls worked from the user's side, not just in the admin settings.

---

**Next:** [Phase 2: Mover →](../02-Mover/README.md)
