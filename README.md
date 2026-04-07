# 🛡️ Vendor Risk Assessment Framework

> A structured, portfolio-grade GRC framework for evaluating third-party vendor risk — built in alignment with **ISO 27001:2022** and **NIST CSF 2.0**.

---

## 📌 Project Overview

This project delivers a complete **Vendor Risk Assessment (VRA) Framework** designed to help organisations identify, score, tier, and mitigate risks introduced by third-party vendors. Rather than applying a one-size-fits-all approach, this framework enables proportionate oversight based on each vendor's actual risk profile.

**Built for:** GRC Analysts, Security Teams, Risk Managers, and Compliance professionals.

---

## 🎯 Key Features

| Feature | Description |
|---|---|
| 📋 **Vendor Register** | Centralised master list of all vendors with classification details |
| ⚖️ **Risk Scoring Matrix** | 8-dimension scoring model (1–5 scale, max 40 points) |
| 📊 **Risk Dashboard** | Auto-calculated risk tiers, scores, and priority actions |
| 🛡️ **Mitigation Strategies** | Tiered controls mapped to ISO 27001:2022 Annex A & NIST CSF 2.0 |
| 📖 **Scoring Guide** | Full definitions and scoring criteria for each dimension |
| 📄 **PDF Report** | Professional framework documentation for stakeholder review |

---

## 🗂️ Repository Structure

```
vendor-risk-assessment-framework/
│
├── Vendor_Risk_Assessment_Framework.xlsx    # Interactive Excel workbook (6 sheets)
├── Vendor_Risk_Assessment_Framework_Report.pdf  # Full framework report (PDF)
└── README.md                                # This file
```

---

## ⚙️ Risk Scoring Methodology

Each vendor is assessed across **8 risk dimensions**. Each dimension is scored **1 (lowest risk) → 5 (highest risk)**.

| # | Dimension | What It Measures |
|---|---|---|
| 1 | **Business Criticality** | Operational dependency on the vendor |
| 2 | **Data Sensitivity** | Classification of data shared or accessible |
| 3 | **Access Level** | Privilege level of system access granted |
| 4 | **Compliance Maturity** | Security posture and certifications held |
| 5 | **Incident History** | Past security incidents and response quality |
| 6 | **Financial Stability** | Risk of vendor insolvency or disruption |
| 7 | **Geographic / Jurisdictional Risk** | Data residency and applicable jurisdiction |
| 8 | **Fourth-Party Risk** | Subprocessor visibility and supply chain depth |

**Total Score = Sum of all 8 dimensions (Max: 40 points)**

---

## 🎨 Risk Tier Thresholds

```
🔴 HIGH RISK    Score ≥ 25/40   → Immediate enhanced due diligence + quarterly audit
🟡 MEDIUM RISK  Score 15–24/40  → Standard due diligence + bi-annual review
🟢 LOW RISK     Score < 15/40   → Basic controls + annual monitoring
```

---

## 🛡️ Mitigation Controls (by Tier)

Controls are aligned with **ISO 27001:2022 Annex A** and **NIST CSF 2.0**:

### 🔴 High Risk
- Mandatory Data Processing Agreement (DPA) with right-to-audit and ≤72hr breach notification SLA
- Full security questionnaire (CAIQ / SIG Lite), ISO 27001 or SOC 2 certificate required
- Least-privilege access, MFA enforced, network segmentation, PAM solution
- Real-time SIEM alerting, monthly reviews, quarterly audits
- Vendor included in Incident Response plan with bi-annual tabletop exercises
- Business Continuity Plan reviewed; exit strategy documented

### 🟡 Medium Risk
- Standard DPA with breach notification clause
- Standard security questionnaire and public compliance review
- RBAC enforced, MFA recommended, bi-annual access reviews
- Bi-annual security review, SIEM log forwarding for critical integrations
- IR contact documented; included in annual IR review cycle

### 🟢 Low Risk
- Standard vendor agreement with GDPR clause if data is processed
- Self-assessment questionnaire and reference checks
- No privileged system access; isolated from sensitive data
- Annual review and manual log checks where applicable

---

## 📊 Sample Results (8 Vendors Assessed)

| Vendor | Score | Risk Tier |
|---|---|---|
| GlobalPay Payments | 31/40 | 🔴 HIGH |
| CloudSecure Ltd | 30/40 | 🔴 HIGH |
| NetGuard Pro | 28/40 | 🔴 HIGH |
| HRConnect SAAS | 26/40 | 🔴 HIGH |
| TechRepair Services | 16/40 | 🟡 MEDIUM |
| DataBridge Analytics | 20/40 | 🟡 MEDIUM |
| CleanDesk FM | 9/40 | 🟢 LOW |
| OfficeSupply Co. | 11/40 | 🟢 LOW |

> **3 HIGH · 2 MEDIUM · 2 LOW** across 8 vendors assessed

---

## 🗺️ Standards Alignment

| Standard | Application in This Framework |
|---|---|
| **ISO/IEC 27001:2022** | Annex A controls: A.5.15, A.5.19–A.5.22, A.5.24–A.5.26, A.5.29–A.5.30, A.8.2, A.8.16 |
| **NIST CSF 2.0** | GV.SC (supply chain), ID.RA (risk assessment), PR.AA (access), DE.CM (monitoring), RS.CO, RC.RP |
| **GDPR / DSGVO** | DPA requirements, data subject rights, SCCs for cross-border transfers |
| **ENISA Guidelines** | ICT supply chain security good practices |

---

## 💡 How to Use

1. **Open the Excel workbook** — start with the `📋 Overview` sheet for orientation
2. **Populate the Vendor Register** with your organisation's vendor list
3. **Score each vendor** in the `⚖️ Risk Scoring` sheet using the `📖 Scoring Guide`
4. **Review the Dashboard** — risk tiers and priority actions are auto-calculated
5. **Apply mitigation controls** from the `🛡️ Mitigation` sheet based on each tier
6. **Share the PDF report** with stakeholders for governance sign-off

---

## 🧠 Skills Demonstrated

- GRC framework design and implementation
- Third-party / supply chain risk management
- ISO 27001:2022 and NIST CSF 2.0 application
- Risk scoring methodology development
- Security control mapping and documentation
- Excel-based risk tooling with formula-driven automation

---

## 👤 Author

**Amaan Akbar Khojani**  
MSc Sociotechnical Cybersecurity — Technische Hochschule Ingolstadt  
🔗 [LinkedIn](https://www.linkedin.com/in/amaan-khojani) · [GitHub](https://github.com/threathawk05)  
📧 amankhojani592@gmail.com

---

## 📄 Licence

This project is released for portfolio and educational purposes. Feel free to adapt it for your own GRC practice.

---

*Part of a GRC portfolio demonstrating practical application of risk management frameworks in a working student cybersecurity context.*
