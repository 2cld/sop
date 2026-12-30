# SOP-SEC-001: Multi-Persona Identity, Privilege & Credential Management

| Metadata | Details |
| :--- | :--- |
| **Document ID** | `SOP-SEC-001` |
| **Version** | `1.1` |
| **Owner** | Principal / Administrator |
| **Review Cadence** | Quarterly |
| **Last Updated** | 2026-12-30 |

---

## 1. Purpose & Architecture Overview

This Standard Operating Procedure (SOP) defines the process for reviewing, updating, delegating, backing up, and maintaining security authorizations across multiple independent business entities.

To prevent credential cross-contamination, enforce least-privilege administration, and simplify offboarding, this procedure enforces a **Three-Layer Architecture**:

* **Layer 0 (Root of Trust — Bitwarden):** The personal master vault. Stores personal credentials, *bootstrap/master credentials* for each business persona, **Domain Admin** credentials, and all 2FA recovery codes.
* **Layer 1 (Business Contexts — Isolated Browser Profiles):** Each business operates inside dedicated browser profiles utilizing that business's designated password manager (e.g., Google Password Manager, Proton Pass, 1Password, Keeper, M365, etc.).
* **Layer 2 (Authentication Bridge — 2FA & Hardware Keys):** YubiKeys/Passkeys, Google Authenticator, and Microsoft Authenticator tokens, strictly prefixed by Persona ID and Role (`USR` vs. `ADM`).

### 1.1 Dual-Account Privilege Separation (User vs. Admin)
For businesses where you hold both a daily operational account and a domain/tenant administrator account:
* **Standard User (`USR`)** is used for daily email, browsing, and routine business tasks inside the primary business browser profile.
* **Domain Admin (`ADM`)** is *never* used for daily email or general web browsing. Its credentials live in **Layer 0 (Bitwarden)** and are accessed only via an Incognito/Private window or a dedicated `ADM` browser profile.

---

## 2. Persona Registry (Source of Truth)

*Maintain this registry as the master index of active environments. Never store actual passwords or secret keys in this document.*

| Persona ID | Entity / Business Name | Standard User (`USR`) | Domain Admin (`ADM`) | Browser Profile(s) | Business Password System | Primary 2FA App |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`PER-00`** | Personal (Root) | `personal@example.com` | N/A | `PER-00 - Core` | Bitwarden (Master) | Google Auth / YubiKey |
| **`PER-01`** | Business Persona 1 | `user@business1.com` | `admin@business1.com` | `PER-01 - [Name] (USR)`<br>`PER-01 - [Name] (ADM)` | Google Password Manager | Google Authenticator |
| **`PER-02`** | Business Persona 2 | `user@business2.com` | `admin@business2.com` | `PER-02 - [Name] (USR)`<br>*(Incognito for ADM)* | Proton Pass | Google Authenticator |
| **`PER-03`** | Business Persona 3 | `user@business3.com` | `admin@business3.com` | `PER-03 - [Name] (USR)`<br>`PER-03 - [Name] (ADM)` | *[e.g., 1Password / Keeper / Other]* | Microsoft Authenticator |

---

## 3. Initial Consolidation & Cleanup Procedure

Execute this procedure once to transition fragmented credentials into the layered architecture.

### 3.1 Layer 0 Setup (Bitwarden)
1. Create a standardized folder structure in Bitwarden:
   * `00 - Personal`
   * `01 - Persona Bootstrap Keys (USR)`
   * `02 - Domain Admin Accounts (ADM)`
   * `99 - Archived Personas`
2. Disable built-in browser password saving and autofill inside `PER-00 - Core` so Bitwarden acts as the sole credential provider at Layer 0.
3. Create bootstrap entries for each persona:
   * `[PER-XX][USR] Master Identity` -> Stored in `01 - Persona Bootstrap Keys (USR)`
   * `[PER-XX][ADM] Domain Admin` -> Stored in `02 - Domain Admin Accounts (ADM)`

### 3.2 Export, Deduplicate & Purge
1. Export existing vaults from **Google Password Manager**, **Proton Pass**, **Bitwarden**, and any **other business password managers** into an encrypted temporary directory (e.g., VeraCrypt volume).
2. Route credentials to their proper layer:
   * **Master/Bootstrap Logins, Domain Admin Logins & 2FA Recovery Codes** -> Save into Bitwarden (Layer 0).
   * **Day-to-Day Business Site Logins** -> Import into the respective business's designated password system inside its `PER-XX (USR)` browser profile.
3. Reconcile duplicates by verifying the active password, deleting stale records, and confirming the `Username` matches the exact `USR` or `ADM` address from Section 2.
4. **Secure Wipe:** Permanently delete all temporary unencrypted CSV/JSON export files and empty the OS trash/recycle bin.

### 3.3 2FA Standardization
1. Audit all tokens in **Google Authenticator** and **Microsoft Authenticator**.
2. Rename every token using the strict role-based prefix format:
   * `[PER-XX][USR] Service Name` (e.g., `[PER-01][USR] Google Workspace`)
   * `[PER-XX][ADM] Service Name` (e.g., `[PER-03][ADM] M365 Global Admin`)
3. Verify cloud sync is active on both authenticator apps and store all 2FA backup/recovery codes inside the corresponding Layer 0 Bitwarden entry's **Notes** field.

---

## 4. Persona Lifecycle Management

### 4.1 Onboarding a New Persona (Add Process)
Follow these steps whenever launching a new business entity or taking on a new client environment:

1. **Assign ID:** Assign the next sequential `Persona ID` (`PER-04`, etc.) and add a row to the **Section 2 Persona Registry**, specifying the business's required password manager (Google, Proton Pass, 1Password, Keeper, etc.).
2. **Create Browser Isolation:**
   * Create a primary browser profile named `PER-XX - [Business Name] (USR)`.
   * *(Optional)* Create a secondary browser profile named `PER-XX - [Business Name] (ADM)`—or establish a rule to always use a Private/Incognito window for `ADM` sessions.
3. **Configure Business Vault:** Log into the business's `USR` account inside the `USR` browser profile and configure its designated password manager.
4. **Register Layer 0 Entries (Bitwarden):**
   * Create `[PER-XX][USR] Master Identity` in `01 - Persona Bootstrap Keys (USR)`.
   * If issued a separate admin account, create `[PER-XX][ADM] Domain Admin` in `02 - Domain Admin Accounts (ADM)`.
5. **Configure 2FA & Store Recovery Codes:**
   * Enroll both `USR` and `ADM` accounts in the designated 2FA app using the `[PER-XX][ROLE] Service Name` format.
   * Save all generated 2FA recovery codes inside the respective Bitwarden entry **Notes** fields.

### 4.2 Offboarding a Persona (Remove Process)
Follow these steps when stepping away from a business, completing a handover, or retiring an entity:

1. **Credential & Admin Handover:**
   * Transfer ownership of the business's native password vault/collections to the incoming administrator.
   * Verify the incoming administrator has working Global/Domain Admin (`ADM`) access before revoking yours.
2. **Revoke Personal & Admin Access:**
   * Remove your personal recovery email/phone number from all business accounts.
   * Have the incoming administrator disable or delete your `[PER-XX][ADM]` and `[PER-XX][USR]` accounts (or rotate passwords if the accounts remain as role-based mailboxes).
   * Delete all `[PER-XX]` 2FA tokens from Google Authenticator and Microsoft Authenticator.
3. **Purge Local Environment:**
   * Delete the `PER-XX (USR)` and `PER-XX (ADM)` browser profiles from all workstations to clear cached sessions, cookies, and local vaults.
4. **Archive Layer 0 Entries:**
   * Move `[PER-XX][USR]` and `[PER-XX][ADM]` entries in Bitwarden to `99 - Archived Personas` (retain for 90 days for audit/handover reference, then permanently delete).
5. **Update Registry:** Remove the row from **Section 2** (or move to an Archived section) and log the change in Section 8.

---

## 5. Staff-Facing Delegation & Sharing Protocol

Use these rules when staff, contractors, or co-administrators need access to business credentials without compromising Layer 0 or Domain Admin isolation.

### 5.1 Core Delegation Rules
* **Never Share Layer 0:** Staff must never be granted access to your personal Bitwarden vault or personal bootstrap keys.
* **No Plaintext Passwords:** Never send passwords via email, SMS, Slack/Teams chat, or unencrypted spreadsheets.
* **Individual Accountability:** Every staff member must log into core business systems (Google Workspace, M365, accounting, etc.) using their *own* named user account—never a shared `USR` or `ADM` login.

### 5.2 Sharing Shared-Portal Logins (Vendors, Utilities, Social)
When multiple staff members must access a single vendor or utility portal that does not support individual user seats:

1. **Use Business-Native Sharing:** Store the credential inside the business's designated password manager (`PER-XX` Layer 1) using a shared folder/collection (e.g., Proton Pass Shared Vault, 1Password Team Vault, or Google Password Manager family/workspace sharing).
2. **One-Time Secret Links (Ad-Hoc Sharing):** If a business lacks a team password manager and you must send a temporary password to a staff member:
   * Transmit the password via an encrypted, self-destructing link (e.g., **Bitwarden Send** with a 1-day expiration and maximum access count of `1`).
   * Send the username and the Bitwarden Send link over two separate channels (e.g., link via email, password/PIN via phone/SMS).
3. **Shared 2FA Handling:**
   * Avoid tying shared vendor portals to your personal authenticator phone.
   * Where supported, route 2FA codes to a shared distribution group (e.g., `ops-alerts@business.com`) or store the TOTP seed inside the business's shared team vault.

### 5.3 Staff Offboarding Checklist (Quick Reference)
When a staff member leaves a business:
1. Suspend/delete their individual domain account (`staff@business.com`) via the `[PER-XX][ADM]` console.
2. Revoke their access to any shared vaults/folders in the business password manager.
3. Rotate passwords for any shared vendor portals they had access to.

---

## 6. Security Audit & Password Rotation Standards

| Tier | Scope | Password Standard | 2FA Requirement |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Root & Admin)** | Bitwarden Master, `[PER-XX][ADM]` Accounts, Registrars, DNS, Banking | 20+ character random password or 5+ word diceware passphrase | Hardware Key (YubiKey/Passkey) or TOTP App (No SMS) |
| **Tier 2 (Business User)** | `[PER-XX][USR]` Primary Logins, Accounting, Payroll, Cloud/RMM | 16+ character random password | TOTP App (`[PER-XX][USR]` prefixed) |
| **Tier 3 (Standard SaaS)** | Vendor portals, utilities, general web tools | 14+ character unique password | TOTP App where available |

---

## 7. Backup & Disaster Recovery ("Break-Glass" Protocol)

### 7.1 Offline Digital Backups
1. **Bitwarden (Layer 0):** Export an **Encrypted JSON** (password-protected) from Bitwarden.
2. **2FA Tokens (Layer 2):** Export QR codes from Google Authenticator (print to physical paper or store inside an encrypted container).
3. **Business Vaults (Layer 1):** Verify cloud sync or export encrypted backups for each business's native password manager.
4. **Storage:** Save encrypted exports to **two dedicated USB drives** (1 kept on-site in a fireproof safe, 1 kept off-site).

### 7.2 Physical Break-Glass Template
*Print the template below, fill it out by hand (never save a filled copy digitally on an unencrypted drive), and seal it in a tamper-evident envelope inside your fireproof safe.*

```text
======================================================================
CONFIDENTIAL — EMERGENCY "BREAK-GLASS" RECOVERY SHEET
Last Verified Date: ____ / ____ / 20____
======================================================================

1. LAYER 0 ROOT VAULT (BITWARDEN)
   Login URL:         bitwarden.com
   Account Email:     ________________________________________________
   Master Password:   ________________________________________________
   2FA Recovery Code: ________________________________________________

2. PRIMARY PERSONAL RECOVERY EMAIL
   Provider / URL:    ________________________________________________
   Account Email:     ________________________________________________
   Password:          ________________________________________________
   2FA Recovery Code: ________________________________________________

3. OFFLINE BACKUP MEDIA & ENCRYPTION KEYS
   USB Drive Locations: [ ] On-Site Safe   [ ] Off-Site Location
   Encrypted JSON / Container Passphrase:
   ___________________________________________________________________

4. EMERGENCY CONTACTS / SUCCESSION INSTRUCTIONS
   Trusted Technical Contact: ________________________________________
   Notes / Special Instructions:
   ___________________________________________________________________
   ___________________________________________________________________
======================================================================
```

---

## 8. Maintenance Schedule & Audit Log

### 8.1 Recurring Cadence
* **Ongoing ("Touch It Once"):** When encountering an unmigrated or weak legacy login, immediately update it inside the appropriate `PER-XX` browser profile and remove stale duplicates.
* **Quarterly (30 Minutes):**
  * Export a fresh Bitwarden Encrypted JSON backup and overwrite both offline USB drives.
  * Run Vault Health / Password Checkup reports across Layer 0 and active Layer 1 profiles; rotate compromised or reused passwords.
  * Verify that `[PER-XX][ADM]` accounts have not been used for daily non-admin tasks.
* **Annually (60 Minutes):**
  * Verify the physical Break-Glass sheet is legible and accurate.
  * Perform a test restore of the Bitwarden Encrypted JSON backup into a temporary test vault.

### 8.2 Audit & Revision Log

| Date | Version | Auditor | Actions Completed | Next Scheduled Audit |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-30 | `1.0` | Principal | Initial SOP creation and 3-persona baseline established. | 2027-03-30 |
| 2026-12-30 | `1.1` | Principal | Added USR/ADM privilege separation, multi-vault support, Staff Delegation protocol, and Break-Glass template. | 2027-03-30 |
