# GUIDE-SEC-002: Step-by-Step Guide to Migrating Credentials from Google Password Manager & Proton Pass into Bitwarden

| Metadata | Details |
| :--- | :--- |
| **Document ID** | `GUIDE-SEC-002` |
| **Version** | `1.0` |
| **Prerequisite** | `GUIDE-SEC-001` (Bitwarden Account Created & Secured) |
| **Purpose** | Safe export, deduplication, import, and secure purge of legacy password vaults |
| **Last Updated** | 2026-12-30 |

---

## Overview

When consolidating credentials from **Google Password Manager** and **Proton Pass** into **Bitwarden**, exported files are temporarily saved in unencrypted plaintext formats (`.csv` or `.json`). Following this guide step-by-step ensures your data is imported cleanly into organized folders, duplicates are resolved without losing active passwords, and all temporary plaintext files are securely destroyed afterward.

---

## Step 1: Prepare a Secure Staging Area

Before exporting any passwords, create a temporary workspace that is easy to locate and completely wipe when finished.

1. Create a temporary folder on your local machine (e.g., `Desktop/Vault_Migration_Temp`).
   * *(Optional — High Security)*: Create a mounted encrypted volume using **VeraCrypt** or an encrypted disk image so unencrypted CSV/JSON files never touch your standard filesystem.
2. Open the **Bitwarden Web Vault** (`https://vault.bitwarden.com`) and create two staging folders in the left sidebar:
   * `Import - Google`
   * `Import - Proton`

---

## Step 2: Export from Google Password Manager

1. Open **Google Chrome** (or navigate to `https://passwords.google.com`) and sign into the Google account you wish to export.
2. Click the **Settings (Gear Icon)** in the top-right corner of Google Password Manager.
3. Locate **Export passwords** and click **Download file**.
4. Enter your operating system login password or PIN when prompted to authorize the export.
5. Save the resulting file as `google-passwords.csv` inside your `Vault_Migration_Temp` folder.
   * *Note: Repeat this step for each Google account/browser profile you are consolidating, naming each file clearly (e.g., `google-personal.csv`, `google-biz01.csv`).*

---

## Step 3: Export from Proton Pass

1. Open the **Proton Pass Web App** (`https://pass.proton.me`) or the Proton Pass browser extension and unlock your vault.
2. Click the **Menu / Settings (Gear Icon)** and select **Settings**.
3. Navigate to the **Export** tab.
4. Select **CSV** (or **JSON** — Bitwarden supports native Proton Pass JSON and CSV formats; **Proton Pass JSON** preserves notes, custom fields, and 2FA TOTP seeds best).
5. Choose **Plaintext (unencrypted)** for the temporary import file, enter your Proton password, and click **Export**.
6. Save the resulting file inside your `Vault_Migration_Temp` folder (e.g., `proton-pass-export.json`).

---

## Step 4: Import Files into Bitwarden Staging Folders

Import each export into its dedicated staging folder so you can audit and deduplicate entries without mixing sources.

### 4.1 Import Google Passwords
1. In the **Bitwarden Web Vault** (`https://vault.bitwarden.com`), click **Tools** in the left-hand navigation menu, then select **Import Data**.
2. Under **Select the format of the import file**, choose **`Chrome (csv)`**.
3. Under **Select the folder to import items into**, select **`Import - Google`**.
4. Click **Choose File**, select `google-passwords.csv`, and click **Import Data**.
5. Confirm the green success banner appears showing the number of imported items.

### 4.2 Import Proton Pass
1. Stay on **Tools** $ightarrow$ **Import Data** in the Bitwarden Web Vault.
2. Under **Select the format of the import file**, choose **`Proton Pass (json)`** (or `Proton Pass (csv)` if you exported CSV).
3. Under **Select the folder to import items into**, select **`Import - Proton`**.
4. Click **Choose File**, select `proton-pass-export.json`, and click **Import Data**.
5. Confirm the green success banner appears.

---

## Step 5: Audit, Deduplicate & Route to Final Folders

Now that all legacy credentials are inside Bitwarden, clean up conflicts and place entries into their permanent home (or route day-to-day business logins to their respective Layer 1 business vaults per `SOP-SEC-001`).

1. **Sort Alphabetically:**
   * Click **All Vaults** in the Bitwarden Web Vault so entries from `Import - Google`, `Import - Proton`, and existing folders appear together in alphabetical order.
2. **Resolve Duplicate Entries:**
   * Scan down the list for identical website names or URLs.
   * **Same Username + Same Password:** Delete the older duplicate entry.
   * **Same Username + Different Password:** Open the login page in a browser, test which password works, keep the verified entry (update it if needed), and delete the stale one.
   * **Different Usernames (e.g., Personal vs. Business Email):** Keep both entries, rename them clearly with a prefix (e.g., `[PER-00] Amazon` vs. `[PER-01] Amazon`), and verify the **Username** field matches the exact email address.
3. **Check Imported Notes & 2FA Seeds:**
   * Open migrated Proton Pass entries to confirm any attached **Notes** or **Authenticator Key (TOTP)** fields transferred properly.
4. **Move to Permanent Folders:**
   * Move verified items out of `Import - Google` and `Import - Proton` into your permanent Bitwarden folders (e.g., `00 - Personal`, `01 - Persona Bootstrap Keys (USR)`, `02 - Domain Admin Accounts (ADM)`).
   * Once both staging folders are empty, delete `Import - Google` and `Import - Proton`.

---

## Step 6: Secure Wipe & Legacy Vault Lockdown (Critical)

Do not skip this step—leaving plaintext exports on disk or leaving old autofill systems active creates security risks and future sync conflicts.

1. **Destroy Plaintext Export Files:**
   * Delete `google-passwords.csv`, `proton-pass-export.json`, and the entire `Vault_Migration_Temp` folder.
   * **Empty your OS Trash / Recycle Bin** immediately.
   * *(If using an encrypted VeraCrypt volume, dismount and delete the temporary container).*
2. **Disable Google Password Manager Autofill:**
   * Open Chrome Settings $ightarrow$ **Autofill and passwords** $ightarrow$ **Google Password Manager** $ightarrow$ **Settings**.
   * Turn **OFF** *Offer to save passwords and passkeys* and *Sign in automatically*.
   * *(Optional)* Once you have verified your Bitwarden vault works across all devices and you have created an Encrypted JSON backup, delete saved passwords from Google Password Manager so they do not sit exposed in your Google account.
3. **Create an Encrypted Bitwarden Backup:**
   * In Bitwarden Web Vault, go to **Tools** $ightarrow$ **Export Vault**.
   * Select **File Format:** `.json (Encrypted)` and choose **Password protected**.
   * Save this encrypted backup to your offline USB backup drive(s).

---

## Migration Sign-Off Checklist

* [ ] Temporary staging folder created and imports separated (`Import - Google` and `Import - Proton`).
* [ ] All entries exported from Google Password Manager and Proton Pass.
* [ ] Data imported cleanly into Bitwarden without formatting errors.
* [ ] Duplicate logins tested, reconciled, and moved to permanent folders.
* [ ] Temporary plaintext `.csv` / `.json` files deleted and OS Trash/Recycle Bin emptied.
* [ ] Google Password Manager autofill turned off on primary workstation(s).
* [ ] Fresh password-protected Encrypted JSON backup saved offline.
