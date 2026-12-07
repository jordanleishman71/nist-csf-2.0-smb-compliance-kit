# NIST CSF 2.0 Small-Business Compliance Checklist & Risk Matrix

**Author:** Jordan Leishman  
**Framework:** NIST Cybersecurity Framework (CSF) 2.0 (Govern, Identify, Protect, Detect, Respond, Recover)  
**Target Environment:** Small-to-Midsize Business (15–75 Employees, Remote/Hybrid Cloud Operations)  

---

## Executive Overview

Small and midsize businesses face enterprise-grade regulatory, vendor, and ransomware threats without dedicated 24/7 security operations centers. This repository provides an audit-ready **NIST CSF 2.0 Control Checklist** paired with a **Qualitative Risk Assessment Matrix** designed to establish baseline governance, protect sensitive customer/operational data, and standardize incident response.

### Scoring & Status Legend
* `[x]` **Implemented:** Control is active, documented, and verified via audit logs or configuration review.
* `[ ]` **In Progress / Planned:** Control is assigned to an owner with a target remediation sprint.
* **Risk Score Formula:** $\text{Risk Score} = \text{Likelihood (1–5)} \times \text{Impact (1–5)}$
  * **15–25 (Critical):** Immediate executive escalation and 7-day remediation SLA.
  * **8–14 (High):** 30-day remediation SLA with compensating controls.
  * **4–7 (Moderate):** 90-day operational backlog item.
  * **1–3 (Low):** Accept risk and review semi-annually.

---

## Part 1: NIST CSF 2.0 Compliance Control Checklist

### 1. GOVERN (GV) — Organizational Context, Risk Strategy & Policy
*Establishing accountability, acceptable risk thresholds, and supply-chain oversight.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **GV.OC-01** | Organizational Context | Document core business processes, statutory obligations (state breach laws, PCI-DSS/HIPAA if applicable), and critical third-party dependencies. | Operations / GRC | `[x]` |
| **GV.RM-01** | Risk Management Strategy | Define formal risk appetite thresholds and executive sign-off criteria for high/critical exceptions. | Leadership / GRC | `[x]` |
| **GV.RR-01** | Roles & Responsibilities | Assign named primary and backup owners for identity governance, backup verification, and breach escalation. | IT / Operations | `[x]` |
| **GV.PO-01** | Policy & SOP Governance | Publish and enforce an annual **Acceptable Use Policy (AUP)**, **Password/MFA Policy**, and **Data Retention Standard** with signed employee acknowledgments. | GRC / HR | `[x]` |
| **GV.SC-01** | Supply Chain Risk (TPRM) | Maintain a centralized SaaS/vendor inventory; require SOC 2 Type II or security questionnaires for vendors handling PII or financial records. | GRC / Procurement | `[ ]` |

### 2. IDENTIFY (ID) — Asset Management, Data Lineage & Risk Assessment
*Maintaining visibility into hardware, SaaS applications, data flows, and vulnerabilities.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ID.AM-01** | Hardware Asset Inventory | Maintain an automated MDM/EDR registry of all corporate laptops, mobile devices, and network appliances with assigned custodians. | IT Admin | `[x]` |
| **ID.AM-02** | Software & SaaS Inventory | Catalog all licensed software, cloud workspaces, and API integrations; decommission unauthorized "Shadow IT" tools quarterly. | IT / Operations | `[ ]` |
| **ID.AM-07** | Data Classification & Lineage | Classify organizational datasets (`Public`, `Internal`, `Confidential/PII`, `Restricted/Financial`) and map storage locations. | Data Governance | `[x]` |
| **ID.RA-01** | Vulnerability Management | Run weekly automated vulnerability scans; patch **Critical (CVSS 9.0+)** flaws within 72 hours and **High (7.0–8.9)** within 14 days. | IT / Security | `[ ]` |

### 3. PROTECT (PR) — Identity, Data Security, Awareness & Platform Hardening
*Preventing unauthorized access and limiting blast radius.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **PR.AA-01** | Identity & MFA Enforcement | Enforce phishing-resistant MFA (FIDO2/authenticator app; no SMS fallback) across SSO, email, payroll, and cloud storage. | IT Admin | `[x]` |
| **PR.AA-05** | Least Privilege & RBAC | Enforce Role-Based Access Control (RBAC); revoke departed employee tokens within 1 hour of HR offboarding notice. | IT / HR | `[x]` |
| **PR.AT-01** | Security Awareness Training | Conduct onboarding and quarterly phishing simulations + data-handling training with 100% completion tracking. | GRC / HR | `[ ]` |
| **PR.DS-01** | Data-at-Rest & Transit Encryption | Enforce AES-256 full-disk encryption (BitLocker/FileVault) on all endpoints and TLS 1.2+ for external data transfers. | IT Admin | `[x]` |
| **PR.PS-01** | Endpoint & Email Hardening | Deploy EDR agents on all endpoints and configure SPF, DKIM, and DMARC (`p=reject`) on corporate email domains. | IT / Security | `[x]` |

### 4. DETECT (DE) — Continuous Monitoring & Anomaly Triage
*Identifying unauthorized activity before exfiltration or encryption occurs.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **DE.CM-01** | Network & Auth Log Monitoring | Centralize SSO login logs, firewall events, and cloud audit trails into a SIEM/log vault with 90-day hot retention. | Security Ops | `[ ]` |
| **DE.CM-09** | Anomalous Behavior Alerts | Configure automated alerts for impossible-travel logins, mass file downloads, mailbox forwarding rule creation, and privilege escalation. | Security Ops | `[x]` |
| **DE.AE-02** | Alert Triage & Classification | Triage high-severity alerts within 30 minutes using a standardized **Event vs. Incident vs. Reportable Breach** decision tree. | SOC / GRC | `[x]` |

### 5. RESPOND (RS) — Incident Containment, Forensics & Notification
*Executing fast containment and meeting statutory breach deadlines.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **RS.MA-01** | Incident Response Playbooks | Maintain step-by-step containment playbooks for BEC/phishing, ransomware, lost/stolen endpoints, and accidental PII disclosure. | GRC / Security | `[x]` |
| **RS.MI-01** | Containment & Eradication | Isolate compromised hosts via EDR, revoke active OAuth/session tokens, and rotate affected service credentials. | IT / Security | `[x]` |
| **RS.CO-02** | Regulatory & Stakeholder Notice | Track statutory state/federal breach notification clocks and coordinate legal counsel sign-off before external disclosures. | Legal / GRC | `[x]` |

### 6. RECOVER (RC) — Resilient Backups & Post-Incident Improvement
*Restoring normal business operations and closing control gaps.*

| Control ID | CSF 2.0 Subcategory | Audit-Ready Requirement & Evidence | Owner | Status |
| :--- | :--- | :--- | :--- | :--- |
| **RC.RP-01** | Immutable 3-2-1-1-0 Backups | Maintain automated daily backups with at least one immutable/air-gapped copy isolated from domain admin credentials. | IT Admin | `[x]` |
| **RC.RP-03** | Backup Integrity & Restore Drills | Verify backup checksums automatically and execute quarterly tabletop + sandbox restoration tests against defined RTO/RPO targets. | IT / Operations | `[ ]` |
| **RC.CO-03** | Post-Incident Root-Cause Review | Publish a blameless Post-Incident Review (PIR) within 5 business days of closure and feed corrective actions back into **GV/PR** controls. | GRC / Operations | `[x]` |

---

## Part 2: Small-Business Operational & Cyber Risk Matrix

| Risk ID | Threat Scenario | Affected CSF Functions | Likelihood (1–5) | Impact (1–5) | Inherent Score | Priority | Primary Mitigating Controls | Target SLA |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **RSK-01** | **Business Email Compromise (BEC) & Payroll Redirect** via credential phishing or session hijacking | `PR.AA`, `DE.CM`, `RS.MI` | 4 | 5 | **20** | **Critical** | Phishing-resistant MFA (`PR.AA-01`), DMARC `p=reject` (`PR.PS-01`), inbox-rule alerting (`DE.CM-09`), out-of-band callback verification for wire/ACH changes | **Active / Continuous** |
| **RSK-02** | **Ransomware Encryption of Shared Cloud/File Storage** halting daily operations | `ID.RA`, `PR.PS`, `RC.RP` | 3 | 5 | **15** | **Critical** | Endpoint EDR (`PR.PS-01`), 72-hr critical patching (`ID.RA-01`), immutable air-gapped backups (`RC.RP-01`) | **Active / Continuous** |
| **RSK-03** | **Third-Party SaaS Vendor Breach** exposing customer PII or billing records | `GV.SC`, `ID.AM`, `RS.CO` | 3 | 4 | **12** | **High** | Vendor SOC 2 vetting (`GV.SC-01`), data minimization & classification (`ID.AM-07`), contractual 48-hr breach notification clauses | **30 Days** |
| **RSK-04** | **Orphaned Accounts & Privilege Creep** following employee offboarding or role changes | `PR.AA`, `ID.AM` | 3 | 4 | **12** | **High** | SSO SCIM auto-deprovisioning (`PR.AA-05`), monthly access reviews for finance/admin roles | **Active / Continuous** |
| **RSK-05** | **Unauthorized "Shadow IT" AI / Cloud Uploads** leaking internal SOPs or client data | `GV.PO`, `ID.AM`, `PR.DS` | 4 | 3 | **12** | **High** | Acceptable Use Policy (`GV.PO-01`), SaaS discovery audit (`ID.AM-02`), DLP rules blocking unapproved public file-sharing links | **30 Days** |
| **RSK-06** | **Theft or Loss of Remote Employee Laptop** in transit or home office | `ID.AM`, `PR.DS`, `RS.MI` | 3 | 3 | **9** | **High** | Mandatory BitLocker/FileVault AES-256 encryption (`PR.DS-01` — qualifies for state encryption safe harbor), MDM remote wipe | **Active / Continuous** |
| **RSK-07** | **Unverified Backup Corruption** discovered only during an outage | `RC.RP` | 2 | 4 | **8** | **High** | Automated checksum validation + quarterly sandbox restore drill (`RC.RP-03`) | **60 Days** |
| **RSK-08** | **Accidental Internal Misdelivery of Low-Sensitivity Operational Logs** (e.g., non-PII SKU/route tables) | `GV.PO`, `DE.AE`, `RS.MA` | 3 | 2 | **6** | **Moderate** | Internal incident logging (`DE.AE-02`), recipient deletion confirmation (`RS.MA-01`), no external regulator notice required | **90 Days** |

---

## Part 3: Governance & Audit Artifacts Included in Repo
1. **`/policies/acceptable-use-policy.md`** — Employee remote-work, endpoint, and generative-AI data-handling standards (`GV.PO-01`).
2. **`/playbooks/breach-triage-matrix.md`** — Decision tree distinguishing operational errors, contained security incidents, encryption safe-harbor events, and reportable statutory breaches (`DE.AE-02` / `RS.CO-02`).
3. **`/audits/quarterly-kpi-tracker.csv`** — Sample CSV template tracking MFA coverage (`%`), mean time to patch (`days`), phishing click rate (`%`), and backup restore verification (`Pass/Fail`).
# nist-csf-2.0-smb-compliance-kit