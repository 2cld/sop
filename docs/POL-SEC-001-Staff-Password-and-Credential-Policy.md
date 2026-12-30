# POL-SEC-001: Staff Password, Account & Credential Sharing Policy

| Metadata | Details |
| :--- | :--- |
| **Document ID** | `POL-SEC-001` |
| **Version** | `1.0` |
| **Audience** | All Staff, Contractors & Authorized Users |
| **Owner** | IT / Operations Administration |
| **Review Cadence** | Annual |
| **Last Updated** | 2026-12-30 |

---

## 1. Purpose & Scope

This policy establishes mandatory security standards for creating, storing, using, and sharing passwords and two-factor authentication (2FA) across all company systems and third-party vendor portals. It applies to all employees, contractors, and authorized personnel.

---

## 2. Core Account & Password Rules

* **Individual Accountability:** Always log into company systems (e.g., email, cloud workspace, accounting, CRM, and internal tools) using your *own* assigned user account. Never share your personal work login with coworkers or supervisors.
* **Approved Password Manager Only:** All work-related credentials must be saved inside the company's designated password manager (`[Company Password Manager Name]`). Do not store work passwords in personal browsers, personal password managers, paper notebooks, or unencrypted files.
* **No Plaintext Transmission:** Never send passwords, PINs, or 2FA codes via email, SMS/text message, Slack, Microsoft Teams, or unencrypted spreadsheets.
* **Work vs. Personal Separation:** Use a dedicated work browser profile for all company tasks. Never mix personal accounts with company browser profiles or vaults.

---

## 3. Password & 2FA Standards

All work accounts must meet the following minimum requirements:

| Account Category | Minimum Length & Complexity | Two-Factor Authentication (2FA) |
| :--- | :--- | :--- |
| **Primary Work Account** (Email / SSO / Workspace) | 16+ characters (random password or 4+ word passphrase) | **Mandatory** — Authenticator App or Hardware Security Key (No SMS) |
| **Financial, Payroll & Core Business Systems** | 16+ characters, unique per service | **Mandatory** — Authenticator App or Hardware Security Key |
| **Vendor, Utility & Standard Web Portals** | 14+ characters, unique per service | **Required** wherever supported by the vendor |

* **Zero Password Reuse:** Never reuse a password across different work portals or reuse a personal password for a work account.
* **Save Recovery Codes:** When setting up 2FA on a new work account, save the backup recovery codes inside the **Notes** field of that entry in the company password manager.

---

## 4. Sharing Credentials with Coworkers & Vendors

When multiple team members need access to a shared vendor, utility, or social media portal that does not support individual user logins:

### 4.1 Approved Sharing Methods
1. **Shared Company Vault / Collection (Preferred):** Store the login inside a designated shared folder within `[Company Password Manager Name]` so IT/Administration can grant or revoke access cleanly.
2. **One-Time Encrypted Links (Ad-Hoc Sharing):** If you must send a temporary password to a coworker or external contractor:
   * Use an approved self-destructing secret link tool (such as **Bitwarden Send** or `[Approved Secret Link Tool]`) set to expire after **24 hours** and **1 view**.
   * **Split-Channel Rule:** Send the link in one channel (e.g., email) and the access PIN or username in a separate channel (e.g., phone call or chat).

### 4.2 Shared 2FA Handling
* Do not link shared vendor portals to an individual employee's personal mobile phone.
* Route 2FA verification codes to an approved shared team mailbox (e.g., `ops-alerts@[domain].com`) or store the authenticator seed inside the shared company vault under IT guidance.

---

## 5. Incident Reporting & Offboarding

### 5.1 Suspected Compromise or Phishing
Notify IT / Operations Administration **immediately** if:
* You suspect your work password or 2FA device has been lost, stolen, or compromised.
* You accidentally enter your work credentials into a suspicious link or phishing page.
* You notice unexpected 2FA login prompts on your phone.

### 5.2 Staff Offboarding & Role Changes
When an employee or contractor leaves the company or changes roles:
1. IT / Administration will suspend their primary user account and revoke access to shared password vaults.
2. Passwords for any shared vendor or utility portals accessed by the departing team member will be rotated immediately.

---

## 6. Revision History

| Date | Version | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 2026-12-30 | `1.0` | Operations / IT | Initial staff-facing password and credential sharing policy published. |
