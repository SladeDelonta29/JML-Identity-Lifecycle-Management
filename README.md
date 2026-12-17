# JML Identity Lifecycle Management — Microsoft Entra ID

**Joiner · Mover · Leaver** identity lifecycle project for **Evercrest Healthy**, a simulated healthcare organization built in my own Microsoft Entra ID tenant.

This project demonstrates how an organization manages a user's access from their first day, through a role change, to their departure, and how every change is verified and recorded for audit.

> 🚧 **Project in progress.** Sections are added as each phase is completed.

## What Is JML?

| Phase | Trigger | Goal |
|---|---|---|
| **Joiner** | A new employee is hired | Grant the access needed for the role on day one, and nothing more |
| **Mover** | An employee changes roles or departments | Grant the new role's access **and remove the old role's access** |
| **Leaver** | An employee leaves the organization | Remove all access promptly and keep records for audit |

The **Mover** phase is often overlooked. When old access isn't removed, users build up permissions over time (**privilege creep**), which breaks the principle of least privilege and creates security risk.

## Project Sections

| # | Section | Contents |
|---|---|---|
| 1 | [Joiner](01-Joiner/README.md) | New hire provisioning and **Joiner verification** |
| 2 | [Mover](02-Mover/README.md) | Role change and **Mover verification** |
| 3 | [Leaver](03-Leaver/README.md) | Offboarding and **Leaver verification** |
| 4 | [Audit and Evidence](04-Audit-and-Evidence/README.md) | How every change was recorded: **audit logs** and **sign-in logs** |

## Environment

- **Platform:** Microsoft Entra ID (Entra admin center)
- **Organization:** Evercrest Healthy (simulated)
- **Approach:** Manual administration with screenshot documentation; PowerShell / Microsoft Graph automation planned as a later phase

## Skills Demonstrated

- Identity lifecycle management (JML)
- User provisioning and deprovisioning in Microsoft Entra ID
- Group-based access control and least privilege
- License management
- Multi-factor authentication (MFA)
- Session revocation and account disablement
- Audit logging and sign-in log review
