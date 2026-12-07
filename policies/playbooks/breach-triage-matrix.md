# Incident & Breach Triage Decision Matrix

**Playbook ID:** SOP-RS-01  
**NIST CSF 2.0 Mapping:** `DE.AE-02`, `RS.MA-01`, `RS.MI-01`, `RS.CO-02`, `RC.CO-03`  
**Target Triage SLA:** Classify within **30 minutes** of alert or report  

---

## 1. Four-Tier Severity & Classification Decision Tree

When an anomaly or operational error is reported, the on-duty GRC/Security analyst classifies the event into one of four tiers before initiating external communication:

| Severity Tier | Classification | Qualifying Criteria | Containment & Action SLA | External Notification Required? |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 4 (Low)** | **Operational / Configuration Event** | Blocked phishing email, failed login attempts stopped by MFA, or internal misdelivery of **Tier 1–2 non-PII data** (e.g., anonymized SKU/route logs). | Log ticket, verify no PII exposed, confirm recipient deletion within **24 hours**. | **No** |
| **Tier 3 (Moderate)** | **Encryption Safe-Harbor Incident** | Lost or stolen corporate laptop/phone where MDM logs confirm **active AES-256 full-disk encryption** and device lock prior to loss. | Trigger MDM remote wipe immediately, rotate user SSO password/tokens within **1 hour**, log incident. | **No** (Exempt under state encryption safe harbor) |
| **Tier 2 (High)** | **Contained Security Incident** | Phishing credential entry caught before mailbox/file access, or accidental misdelivery of **Tier 3 PII** to a known trusted vendor who confirms deletion in writing within **1 hour** without viewing. | Revoke active sessions immediately, enforce password/MFA reset, obtain signed deletion attestation, complete PIR in 5 days. | **No** (Documented internal containment; review with counsel) |
| **Tier 1 (Critical)** | **Reportable Data Breach / Active Intrusion** | Confirmed unauthorized access/exfiltration of **unencrypted Tier 3/4 PII** (SSNs, driver's licenses, financial/health records), active ransomware, or confirmed Business Email Compromise (BEC). | **Immediate (<15 min):** Isolate host via EDR, revoke all OAuth/SSO tokens, freeze wire/ACH changes, preserve forensic logs, engage legal counsel. | **Yes** (Start statutory state/federal notification clock) |

---

## 2. Step-by-Step Containment Checklist (`RS.MI-01`)
1. **Isolate & Revoke (0–15 Minutes):** Quarantine affected endpoints in EDR; revoke active session cookies and OAuth app grants in the identity provider.
2. **Preserve Evidence (15–30 Minutes):** Export SSO sign-in logs, mailbox audit logs (checking for unauthorized inbox forwarding rules), and cloud file-access trails before altering configurations.
3. **Assess Data Scope (30–120 Minutes):** Identify exact records accessed or exfiltrated (`ID.AM-07` classification) and determine affected individuals' states of residence.
4. **Legal & Regulatory Escalation (Tier 1 Only):** Deliver factual timeline to executive leadership and outside breach counsel to manage statutory notification deadlines.
5. **Post-Incident Review (`RC.CO-03`):** Within **5 business days** of closure, document root cause and update `README.md` controls or AUP rules to prevent recurrence.
6. 
