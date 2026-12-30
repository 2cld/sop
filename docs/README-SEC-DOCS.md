# Security & Identity Documentation Suite (`SEC-DOCS`)

| Metadata | Details |
| :--- | :--- |
| **Suite ID** | `SEC-DOCS` |
| **Version** | `1.1` |
| **Owner** | Principal / Administrator |
| **Last Updated** | 2026-12-30 |

---

## Overview

This documentation suite establishes a standardized, layered approach to identity, privilege, and credential management across personal and multi-business environments. It separates administrative governance, end-user onboarding, legacy vault migration, staff-facing compliance policies, and recurring audit logs into modular Markdown documents ready for Git repositories or static documentation engines (such as MkDocs).

---

## Document Index

| Document ID | File Name | Target Audience | Summary & Purpose |
| :--- | :--- | :--- | :--- |
| **`SOP-SEC-001`** | [`SOP-SEC-001-Multi-Persona-Credential-Management.md`](./SOP-SEC-001-Multi-Persona-Credential-Management.md) | Principal / System Administrator | Master governance SOP defining the Three-Layer Architecture (Bitwarden Layer 0, isolated business browser profiles, and 2FA bridge), `USR` vs. `ADM` privilege separation, Persona Registry, onboarding/offboarding workflows, Break-Glass recovery template, and audit schedules. |
| **`POL-SEC-001`** | [`POL-SEC-001-Staff-Password-and-Credential-Policy.md`](./POL-SEC-001-Staff-Password-and-Credential-Policy.md) | All Staff, Contractors & Authorized Users | Standalone, external-ready policy governing individual account accountability, approved company password managers, minimum password/2FA standards, secure credential sharing (shared vaults & one-time links), and incident reporting. |
| **`GUIDE-SEC-001`** | [`GUIDE-SEC-001-Create-Bitwarden-Account.md`](./GUIDE-SEC-001-Create-Bitwarden-Account.md) | New Vault Owners & Administrators | Step-by-step setup guide for creating a Bitwarden account, configuring a Diceware Master Passphrase, enabling mandatory Two-Step Login (TOTP/Passkey), saving the 32-character Recovery Code, disabling browser password saving, and preparing a physical Break-Glass sheet. |
| **`GUIDE-SEC-002`** | [`GUIDE-SEC-002-Migrate-Google-and-Proton-to-Bitwarden.md`](./GUIDE-SEC-002-Migrate-Google-and-Proton-to-Bitwarden.md) | Vault Owners & Administrators | Step-by-step migration runbook for exporting credentials from Google Password Manager (`.csv`) and Proton Pass (`.json`), importing into isolated Bitwarden staging folders, deduplicating records, and securely wiping plaintext export files. |
| **`LOG-SEC-001`** | [`LOG-SEC-001-Quarterly-Audit-and-Backup-Log.md`](./LOG-SEC-001-Quarterly-Audit-and-Backup-Log.md) | Principal / System Administrator | Quarterly security audit checklist, Markdown backup verification table, and embedded CSV template for tracking offline exports, vault health checks, `USR`/`ADM` separation reviews, and annual Break-Glass restore tests. |

---

## Recommended Implementation Workflow

Follow this sequence when deploying this framework from scratch or onboarding a new environment:

1. **Bootstrap Layer 0 (`GUIDE-SEC-001`):** Create and harden the master Bitwarden vault, enable 2FA, and seal the physical Break-Glass sheet.
2. **Consolidate & Migrate (`GUIDE-SEC-002`):** Export legacy credentials from Google Password Manager and Proton Pass, deduplicate entries, and securely purge temporary plaintext files.
3. **Establish Multi-Persona Governance (`SOP-SEC-001`):** Populate the Persona Registry (`PER-00` through `PER-XX`), isolate business browser profiles, separate `USR` and `ADM` accounts, and schedule quarterly backups and audits.
4. **Publish Staff Standards (`POL-SEC-001`):** Customize the company name and approved password manager placeholders in `POL-SEC-001` and distribute to employees and contractors.
5. **Log Quarterly Audits (`LOG-SEC-001`):** Record every quarterly backup verification, vault health review, and annual Break-Glass restore test in the verification log.

---

## Suggested Repository Structure

```text
security-docs/
├── README-SEC-DOCS.md
├── SOP-SEC-001-Multi-Persona-Credential-Management.md
├── POL-SEC-001-Staff-Password-and-Credential-Policy.md
├── GUIDE-SEC-001-Create-Bitwarden-Account.md
├── GUIDE-SEC-002-Migrate-Google-and-Proton-to-Bitwarden.md
└── LOG-SEC-001-Quarterly-Audit-and-Backup-Log.md
```
