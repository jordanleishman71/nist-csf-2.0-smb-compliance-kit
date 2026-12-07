# Enterprise Acceptable Use & Data Handling Policy (AUP)

**Policy ID:** POL-GV-01  
**NIST CSF 2.0 Mapping:** `GV.PO-01`, `ID.AM-07`, `PR.AA-01`, `PR.DS-01`  
**Owner:** Governance, Risk & Compliance (GRC) / Human Resources  
**Review Cadence:** Annual (Mandatory onboarding & annual employee sign-off)  

---

## 1. Purpose & Scope
This policy establishes mandatory security and data-governance rules for all employees, contractors, and third-party vendors accessing company systems, cloud workspaces, or datasets from remote or hybrid environments.

## 2. Dataset Classification & Handling Rules (`ID.AM-07`)
All company records must be handled according to four sensitivity tiers:

| Classification Tier | Examples | Storage & Sharing Rule |
| :--- | :--- | :--- |
| **Tier 1: Public** | Published marketing copy, public job postings, open-source documentation | Approved for public distribution. |
| **Tier 2: Internal** | SOPs, org charts, internal KPI reports, project roadmaps | Restricted to authenticated company workspaces; no public "anyone with link" sharing. |
| **Tier 3: Confidential / PII** | Customer names, emails, phone numbers, driver's licenses, employee HR files | Encrypted at rest and in transit; access restricted by Role-Based Access Control (`PR.AA-05`). |
| **Tier 4: Restricted / Financial** | Bank routing/ACH records, tax IDs/SSNs, API keys, passwords, encryption keys | Strict least-privilege access; out-of-band phone verification required before any payment/ACH change. |

## 3. Identity, Endpoints & Remote Work (`PR.AA-01`, `PR.DS-01`)
* **Multi-Factor Authentication (MFA):** Phishing-resistant MFA (authenticator app or hardware FIDO2 key; SMS fallback prohibited) is mandatory on SSO, email, payroll, and cloud storage.
* **Endpoint Encryption & Locking:** Company-issued laptops must run full-disk AES-256 encryption (BitLocker/FileVault), active EDR monitoring, and automatic screen lock after 5 minutes of inactivity.
* **Offboarding Revocation:** IT must revoke all SSO, OAuth, and VPN tokens within **1 hour** of HR offboarding notice.

## 4. Generative AI & Third-Party SaaS ("Shadow IT") Controls (`ID.AM-02`)
* Employees may only use IT-approved SaaS and AI tools listed in the corporate software registry.
* **Zero-PII Prompt Rule:** Employees must **never** paste Tier 3 (Confidential/PII) or Tier 4 (Restricted/Financial) data, proprietary source code, or unredacted client contracts into public or consumer-tier generative AI tools.
* Any new SaaS tool requesting OAuth permissions to corporate email or cloud storage requires prior GRC/IT security review (`GV.SC-01`).

## 5. Reporting Obligations
Suspected phishing emails, lost/stolen devices, or accidental external file shares must be reported to Security/GRC within **30 minutes** of discovery. Good-faith reporting carries zero disciplinary penalty.
