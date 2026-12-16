# Ezerant Security, Inc. 
# Master Company Profile & Portfolio Anchor

> *Fictional enterprise created for cybersecurity, GRC, cloud security, SOC, automation, and AI governance portfolio projects. Ezerant Security, Inc., its personnel, customers, suppliers, and findings are invented for training and demonstration purposes.*

---

## 1. About Ezerant Security, Inc.

Ezerant Security, Inc. ("Ezerant") is a U.S.-based B2B **workforce scheduling Software-as-a-Service (SaaS)** company serving **hospitals and hospital networks** alongside **multi-store retail chains**. Operational managers use Ezerant's platform to forecast demand, verify shift eligibility and clinical credentials, and publish schedules; clinicians and hourly retail associates use the web and mobile portals to view rotas and swap shifts.

* **Headcount & Footprint:** **240 employees** operating out of **one headquarters office** in Reston, Virginia (hybrid-capable workforce).
* **Revenue & Stage:** ~$48M ARR, scaling upmarket into enterprise acute-care health systems and multinational retail chains (with optional EU tenant hosting).
* **Engineering Model:** Ezerant writes and maintains all core platform software in-house; development is not outsourced.
* **Cloud & Identity Stack:** Multi-tenant customer SaaS runs exclusively on **Amazon Web Services (AWS)**; corporate IT, email, identity, and endpoint governance run on **Microsoft 365 and Microsoft Entra ID**.

---

## 2. The 12-Month Compliance Deadline & Commercial Triggers

Ezerant's largest customer—a regional acute-care hospital network representing 18% of ARR—will renew its contract only if Ezerant achieves **all three assurance milestones within 12 months**:
1. A clean **SOC 2 Type II** report covering Security, Availability, and Confidentiality.
2. Certification to **ISO/IEC 27001:2022** (the sole active edition following the October 31, 2025 retirement of ISO 27001:2013, including its 2024 climate-action amendment).
3. A documented, operational **AI Governance Program** aligned to **NIST AI RMF 1.0** (with an **ISO/IEC 42001:2023** readiness roadmap) governing Ezerant's scheduling algorithms and generative AI copilots.

Simultaneously, hospital buyers are tightening Business Associate Agreement (BAA) audits ahead of the **July 19, 2027 compliance date** for HHS OCR's 2026 HIPAA Privacy Final Rule and preparing for anticipated HIPAA Security Rule requirements (mandatory MFA, asset inventories, encryption, 72-hour recovery testing, and annual Business Associate attestations). Until now, nobody at Ezerant has owned compliance, risk management, or security operations automation full time. You join as Ezerant's **first GRC Analyst & AI Governance Lead**, reporting directly to **Nadia Okafor, Chief Information Security Officer (CISO)**.

---

## 3. People and Key Roles

| Name & Title | Primary Ownership & Portfolio Relevance |
| :--- | :--- |
| **Marcus Vance**, Chief Executive Officer (CEO) | Executive Sponsor; sets enterprise risk appetite, funds security/AIMS budgets, and approves Critical risks (`20–25`). |
| **Nadia Okafor**, CISO & Head of AI Governance | Your manager; owns the Security & AI Governance programs, chairs the AIGSC, approves High risks (`13–19`), and owns `EZ-AI-07`. |
| **Carlson Akaolisa**, GRC Analyst & AI Governance Lead | Owns the Risk Register, SOC 2 / ISO 27001 / NIST AI RMF controls, TPRM assessments, compliance automation, and AIGSC operations. |
| **Elena Rostova**, General Counsel & DPO | Owns contracts (MSAs, DPAs, BAAs), privacy compliance (HIPAA, GDPR, CCPA, Fair Workweek, EU AI Act, Colorado SB 26-189), and independent AIGSC oversight. |
| **Devon Park**, VP of Engineering | Owns the AWS production environment, scheduling codebase, admin console, customer database, CI/CD pipelines, `EZ-AI-06`, and legacy `EZ-AI-10`. |
| **Rachel Kim**, VP of Product Management | Owns the hospital/retail scheduling roadmap, product analytics, and AI System Ownership for customer-facing AI (`EZ-AI-01`–`EZ-AI-05`). |
| **Carlos Mendez**, VP of Customer Success | Owns enterprise customer onboarding, security questionnaire escalations, support operations, and `EZ-AI-09`. |
| **Hannah Lindholm**, Head of People Operations | Owns the HRIS, joiners/movers/leavers (JML) triggers, mandatory training LMS, `EZ-AI-08`, and independent AIGSC oversight. |
| **Platform Operations Manager** *(reports to Devon Park)* | Day-to-day AWS operations, EKS clusters, RDS/S3 backups, CloudTrail/VPC Flow logs, and SOC alert forwarding. |
| **IT Support Lead** *(reports to Nadia Okafor)* | Staff laptops (Windows/macOS), Microsoft 365, Microsoft Entra ID (SSO/MFA/Conditional Access), and corporate password manager. |
| **Customer Support Lead** *(reports to Carlos Mendez)* | Frontline support agents, support ticketing platform, and customer escalation queues. |
| **Finance Director** *(reports to CEO)* | Corporate finance/ERP system, supplier payments, corporate cards, and vendor purchase-order gates. |

---

## 4. Key Systems, Cloud Architecture & AI Inventory

### 4.1 Production & Corporate Technology Stack
* **AWS Production Platform (`us-east-1` primary; `eu-central-1` optional EU retail tenants):** Multi-tenant scheduling SaaS on `Amazon EKS`, customer workforce database on `Amazon RDS (Aurora PostgreSQL)` storing clinician/retail staff names, licenses, contact details, and shift histories, object storage on `Amazon S3` with `AWS KMS`, and telemetry via `AWS CloudTrail` and `GuardDuty`.
* **Internal Admin Console (AWS-hosted):** Used by Ezerant engineering and support staff to administer customer tenants; grants direct visibility into hospital and retail staff records.
* **Corporate Identity, Productivity & Security (Microsoft Stack):** **Microsoft Entra ID** (corporate SSO, RBAC, Conditional Access), **Microsoft 365** (Exchange Online, SharePoint, Teams, Purview), **Microsoft Defender for Endpoint**, and corporate password manager across 240 staff laptops.
* **Business & Engineering Operations:** GitHub Enterprise (source code & Actions CI/CD), Jira (engineering & remediation tracking), customer support ticketing tool, HRIS, finance/ERP system, and planned GRC/SOAR automation stack (**Vanta/Drata** for continuous control monitoring + **Tines/Python/REST API webhooks** linking Entra ID, AWS, and Jira).

### 4.2 Enterprise AI System Inventory (`EZ-AI-01` through `EZ-AI-10`)

| ID | System Name | Hosting / Supplier | Scope & Risk Class | Owner |
| :--- | :--- | :--- | :--- | :--- |
| `EZ-AI-01` | **Ezerant AutoScheduler** | In-house (`AWS SageMaker`) | Customer-facing — **High-Risk** | Rachel Kim |
| `EZ-AI-02` | **Clinical Credential & Acuity Matcher** | In-house (`AWS SageMaker`) | Hospitals — **High-Risk** | Rachel Kim |
| `EZ-AI-03` | **DemandPulse Forecaster** | In-house (`AWS SageMaker`) | Hospitals & Retail — **Limited-Risk** | Rachel Kim |
| `EZ-AI-04` | **ShiftAssist Manager Copilot** *(planned MCP shift tool)* | In-house (`Amazon Bedrock`) | Managers — **Limited-Risk** | Rachel Kim |
| `EZ-AI-05` | **CrewSwap Employee Chatbot** | In-house (`Amazon Bedrock`) | Shift Workers — **Limited-Risk** | Rachel Kim |
| `EZ-AI-06` | **GitHub Copilot Enterprise** | Third-Party (GitHub/Microsoft) | Internal Eng — **Limited-Risk** | Devon Park |
| `EZ-AI-07` | **Internal Enterprise LLM Workspace** | Third-Party Enterprise SaaS | All 240 Staff — **Limited-Risk** | Nadia Okafor |
| `EZ-AI-08` | **TalentMatch ATS Screener** | Third-Party HR SaaS | Internal HR — **High-Risk** | Hannah Lindholm |
| `EZ-AI-09` | **Support Auto-Triage & Call Summarizer** | Third-Party SaaS | Internal Support — **Minimal-Risk** | Carlos Mendez |
| `EZ-AI-10` | **Legacy Staffing Rules Script (Deprecated)** | In-house (`AWS EC2`) | 4 Legacy Retail Tenants — **Limited-Risk** | Devon Park |

---

## 5. Third-Party Supplier Ecosystem (12 Core Vendors)

| # | Supplier | Service Provided | Data Sensitivity | TPRM Tier |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Amazon Web Services (AWS)** | Production cloud IaaS/PaaS + Amazon Bedrock foundation model gateway | Customer workforce PII & incidental PHI | Critical |
| 2 | **Microsoft (M365 & Entra ID)** | Corporate email, collaboration, SSO identity provider, endpoint security | Internal Confidential & employee PII | Critical |
| 3 | **PayGrid** | Employee payroll & tax processing | Restricted employee financial PII | High |
| 4 | **GitHub Enterprise** | Source code hosting, CI/CD, and Copilot (`EZ-AI-06`) | Proprietary source code & IP | High |
| 5 | **SupportOps Ticketing SaaS** | Customer support ticketing & AI auto-triage (`EZ-AI-09`) | Customer staff names & contact PII | High |
| 6 | **TalentMatch HR Tech** | Applicant tracking & AI resume screening (`EZ-AI-08`) | Restricted candidate PII | High |
| 7 | **Enterprise LLM Workspace** | Approved internal generative AI platform (`EZ-AI-07`) | Internal & approved Confidential data | Moderate |
| 8 | **VaultKey Password Manager** | Corporate credential vault | Administrative & SaaS secrets | High |
| 9 | **ProductMetrics Analytics** | SaaS feature telemetry & usage analytics | Pseudonymized user metadata | Moderate |
| 10 | **Regional Retail Traffic Data** | External foot-traffic & labor benchmark feeds (`EZ-AI-03`) | Commercial licensed datasets | Moderate |
| 11 | **MailPulse Marketing** | External marketing newsletters & campaigns | Business contact emails | Low |
| 12 | **Reston Office Cleaning Co.** | Physical facility cleaning (after-hours Reston HQ access) | Physical security / clean-desk exposure | Low |

---

## 6. Customers & Regulatory Exposure

* **Hospital Systems (Largest Revenue Share):** Strict MSAs and BAAs restricting sub-processors, prohibiting cross-tenant AI training, requiring strict safeguarding of clinician rosters and incidental hospital census/acuity PHI, and demanding annual security/AI assurance questionnaires prior to renewal.
* **Retail Chains:** Multi-state and EU store footprints requiring strict enforcement of municipal/state **Fair Workweek** predictive-scheduling rules (Oregon, Chicago, NYC, SF, LA County), federal **Title VII / ADA / FLSA**, **CCPA/CPRA ADMT**, **Colorado SB 26-189**, **Texas TRAIGA**, **GDPR / UK GDPR**, and **EU AI Act** obligations.

---

## 7. Current Baseline ("What Exists Today")

* **Incomplete Risk Register:** A year-old spreadsheet with 21 half-finished rows (e.g., *"Weak access control — High"*) with no owners, scores, or treatment plans.
* **Untested Incident Response:** A generic IR plan drafted 18 months ago that has never been exercised in a tabletop drill, with no AI-specific or cloud-containment playbooks.
* **Missing Inventories & Automation:** No authoritative asset inventory, no complete vendor risk register, manual HR-to-IT offboarding via email, and no automated GRC evidence collection.
* **Early Security & AI Gaps:** CloudTrail and Entra ID logs exist in silos without centralized SIEM correlation or automated alerting; AI policies (`EZ-POL-AI-001`–`005`) were just approved and require operational rollout across engineering, HR, and AWS pipelines.

---

## 8. Enterprise Risk Scoring Rules & Risk Appetite

Ezerant scores all security, operational, vendor, and AI risks on a single unified **5 × 5 scale** ($\text{Risk Score} = \text{Likelihood} \times \text{Impact}$, range `1–25`) so the Corporate Risk Register and AI Governance Policy Suite share one consistent math engine. For Impact, evaluate four harm dimensions—**Financial Loss, Customer/Clinical Safety Impact, Legal/Contract Exposure, and Operational Disruption**—and record the **highest (worst)** score.

| Likelihood | Frequency Definition | Impact | Worst-Case Harm Definition |
| :--- | :--- | :--- | :--- |
| **1 – Rare** | Less than once in 5 years | **1 – Minimal** | `< $10k`; no customer/safety impact; no legal/contract exposure; negligible disruption |
| **2 – Unlikely** | Once every 2–5 years | **2 – Minor** | `$10k–$50k`; a few customers mildly affected; minor contract issue; `< 1 day` disruption |
| **3 – Possible** | Once every 1–2 years | **3 – Moderate** | `$50k–$250k`; several customers affected; possible contract breach; `≥ 1 day` disruption |
| **4 – Likely** | About once a year | **4 – Major** | `$250k–$1M`, major customer contract at risk, serious legal/regulatory exposure, or clinical near-miss |
| **5 – Almost Certain** | Several times a year | **5 – Severe** | `> $1M`, loss of anchor hospital/retail customer, regulatory enforcement, patient safety harm, or multi-day outage |

### Unified Risk Bands, Escalation & Acceptance Authority
* **Low (`1–4`):** Monitor annually; accepted by the **Risk / System Owner**.
* **Medium (`5–12`):** Accepted by the **Risk / System Owner**. Any score **`10–12`** requires a written treatment plan tracked in Jira/GRC.
* **High (`13–19`):** Mandatory written treatment plan with milestones; accepted by the **CISO** (general IT/security risks) or **AIGSC** (AI risks).
* **Critical (`20–25`):** Escalate to the **Executive Leadership Team within 5 business days**; deployment blocked or suspended; accepted solely by the **CEO** (jointly with **General Counsel** for AI risks).

### Board Risk Appetite
* **Very Low:** Breaking laws, hospital BAAs, Fair Workweek statutes, or clinical patient-safety safeguards.
* **Low:** Customer data confidentiality (tenant isolation) and core AWS platform availability.
* **Moderate:** Adopting vetted internal productivity tools, automation workflows, and bounded advisory AI features.

---

## 9. Initial Discovery Backlog: 16 Cross-Domain Findings

*(Every finding below serves as live input for a specific portfolio project—Risk Register, IAM, AWS Cloud, SOC/IR, GRC Automation, or AI/MCP Security.)*

| Finding ID | Finding Summary | Primary Portfolio Project Track |
| :--- | :--- | :--- |
| `EZ-FND-01` | **Orphaned Leaver Accounts:** 11 former employees still had active accounts in the AWS Admin Console (with access to hospital staff records) months after leaving; no automated HRIS-to-Entra ID/AWS deprovisioning exists. | IAM (`Entra ID`), GRC Automation (`Tines/Python`), Risk Register |
| `EZ-FND-02` | **Unverified Supplier Bank Changes:** Finance approves supplier bank-account changes based solely on inbound email requests with zero out-of-band callback verification. | GRC Risk Register, Financial/BEC Controls, Security Awareness |
| `EZ-FND-03` | **Over-Privileged Support Access:** The support ticketing tool has a single flat permission role, allowing every Tier-1 agent to view full hospital staff rosters even on routine password tickets. | IAM / Least Privilege, SOC 2 CC6, Risk Register |
| `EZ-FND-04` | **Uncontrolled Laptop Data Exports:** Support agents routinely export ticket reports containing hospital staff contact details as local CSV spreadsheets onto corporate laptops. | M365 Purview DLP (`SC-900`), Endpoint Security, HIPAA |
| `EZ-FND-05` | **Untested AWS Backups:** Nightly `Amazon RDS` and `S3` backups run automatically, but full platform restoration and 72-hour RTO recovery have never been tested. | AWS Cloud (`SAA-C03`), Business Continuity, SOC 2 Availability |
| `EZ-FND-06` | **No MFA on AWS Production Admin Accounts:** Privileged AWS IAM administrator accounts can modify or delete production resources without Multi-Factor Authentication enforced. | AWS IAM Security, Risk Register, Compliance Automation (`Vanta/Drata`) |
| `EZ-FND-07` | **Untested Incident Response Plan:** A generic IR plan exists on SharePoint, but Ezerant has never run a tabletop exercise or built cloud/ransomware/AI containment playbooks. | SOC / Incident Response (`SAL1`), ISO 27001 A.5.24 |
| `EZ-FND-08` | **Zero Security & AI Awareness Training:** Staff have never received phishing or AI literacy training; employees regularly click test lures and paste internal notes into personal LLMs. | GRC Program, `EZ-POL-AI-003` Rollout, EU AI Act Art. 4 |
| `EZ-FND-09` | **No Admin-Console Login Alerting or SIEM Correlation:** Nobody is alerted on anomalous Admin Console, Entra ID, or AWS CloudTrail logins; logs are not ingested into a centralized SIEM. | SOC Detection Engineering (`SAL1`), CloudTrail/SIEM Lab |
| `EZ-FND-10` | **Unvetted Third-Party Suppliers:** Business units onboard SaaS and AI vendors via corporate cards with zero security, privacy, or AI due diligence. | TPRM Vendor Pack, `EZ-POL-AI-005`, Procurement Gate |
| `EZ-FND-11` | **Single Point of Engineering Failure:** Only one senior engineer knows how to rebuild the production customer database and core AWS networking from scratch (undocumented IaC). | Business Continuity, AWS Infrastructure-as-Code, Risk Register |
| `EZ-FND-12` | **Indefinite Hospital Data Retention:** Terminated hospital customers' staff records remain stored indefinitely in AWS `RDS`/`S3` with no automated retention or cryptographic deletion workflow. | Data Privacy (`EZ-POL-AI-002`), AWS KMS Erasure, HIPAA |
| `EZ-FND-13` | **Shadow AI & Incidental PHI Exposure:** Hospital census/acuity integrations occasionally pass patient identifiers into staging logs, while support reps pasted raw client tickets into free public ChatGPT accounts. | AI Governance (`EZ-POL-AI-002`/`003`), DLP & PHI Filtering |
| `EZ-FND-14` | **Unmonitored Legacy ML Script (`EZ-AI-10`):** A deprecated staffing script still runs on an untagged `AWS EC2` instance serving 4 legacy retail tenants with no owner, drift checks, or patching. | AWS Asset Inventory, AI Governance (`EZ-POL-AI-001`), Decommissioning |
| `EZ-FND-15` | **Unsecured Agentic MCP Prototype (`EZ-AI-04`):** Engineering prototyped a Model Context Protocol (MCP) server letting `ShiftAssist` write schedule updates directly to the staging API using a shared admin token and no prompt-injection guardrails. | AI Security (`TryHackMe AI1` / MCP Architecture Lab), `EZ-POL-AI-004` |
| `EZ-FND-16` | **Manual Compliance Evidence Bottleneck:** All SOC 2, ISO 27001, and customer questionnaire evidence is gathered manually via screenshots in spreadsheets, adding 30+ days to enterprise hospital sales cycles. | Technical GRC Engineering (`Vanta/Drata`, APIs, Jira/GitHub Issues) |
