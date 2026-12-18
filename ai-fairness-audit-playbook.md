# AI Fairness Audit Playbook (v1.1)

**Owner:** AI Governance Team
**Target Audience:** Engineering Leads, Data Scientists, PMs
**Last Updated:** December 2026

## 1. Vision & Purpose
This Playbook establishes a centralized, standardized framework for evaluating and mitigating bias across an organization's AI portfolio. By integrating qualitative historical research (HCAT — Historical Context Assessment Tool) with quantitative validation, teams can produce defensible, auditable fairness assessments.

### Strategic Value Proposition
🛡️ **Risk Mitigation & Compliance**
- **Regulatory Readiness**: Aligns AI development with emerging global standards (e.g., EU AI Act, NIST AI RMF), reducing legal and compliance risk.
- **Proactive Defense**: Identifies potential discriminatory patterns before deployment, significantly reducing liability and remediation costs.
- **Brand Protection**: Preserves institutional trust by preventing algorithmic bias incidents that lead to public scrutiny.

🚀 **Operational Excellence**
- **Standardized Auditing**: Replaces ad-hoc reviews with a repeatable process to ensure consistent quality across models and teams.
- **Efficiency at Scale**: Uses a Tiered Audit approach to provide lightweight automated checks for low-risk systems while directing expert resources to high-impact models.
- **Accelerated Time-to-Market**: Clear pass/fail criteria reduce ambiguity in compliance reviews and speed deployment where appropriate.

### The ROI Framework
The playbook balances depth with speed to maximize return on governance by catching the majority of statistical disparities through automated Tier 1 checks while reserving deeper analyses for higher-risk systems.

## 2. Integrated Workflow
The Playbook operates as a four-stage pipeline where each component informs the next:
HCAT (Historical Context Assessment) → FDST (Fairness Definition Selection) → BSIT (Bias Source Identification) → Fairness Metrics & Validation

```mermaid
---
id: 121f3723-dc83-4530-99a4-4c4d0b5e034e
---
graph TD
    Step1(["<b>Stage 1: HCAT </b><br/><i>Identifies systemic patterns & redlining</i><br/>⏱️ 1-2 days"]) 
    Step2(["<b>Stage 2: FDST</b><br/><i>Chooses the mathematical objective</i><br/>⏱️ 1 day"]) 
    Step3(["<b>Stage 3: BSIT</b><br/><i>Locates bias in data vs. labels</i><br/>⏱️ 1-2 days"]) 
    Step4(["<b>Stage 4: Metrics Selection</b><br/><i>Calculates disparities & error rates</i><br/>⏱️ 1 day"]) 
    Step5(["<b>Mitigation & Governance</b><br/><i>Implementation of fixes & sign-off</i><br/>⏱️ Ongoing"]) 

    Step1 -->|"Informs with risk matrix<br/>& historical patterns"| Step2
    Step2 -->|"Guides with fairness criteria<br/>& trade-off analysis"| Step3
    Step3 -->|"Shapes with bias sources<br/>& detection methods"| Step4
    Step4 -->|"Feeds back results<br/>& performance metrics"| Step5
    Step5 -.->|"Iterative improvement<br/>& reassessment"| Step1

```

## 3. Implementation Guidelines
### Organizational Integration
* **Time Requirement:** Initial audit: 3–5 days; Retraining audits: 1 day.
* **Expertise:** Designed for experienced data scientists and ML engineers. Consult a senior fairness specialist (internal or external) for "Red Zone" disparities (>15%).
* **Tooling:** Integrate with existing CI/CD via Python (Fairlearn/AIF360) and documentation using model cards.

### Tiered Implementation Approach
**Tier 1 (Essential - 4 hours)**: Lightweight assessment for all projects
- Basic fairness checklist integration
- Automated risk scoring
- Self-service documentation

**Tier 2 (Standard - 1–2 days)**: Comprehensive audit for medium-risk domains
- Full component execution
- Cross-functional stakeholder involvement
- Detailed mitigation planning

**Tier 3 (Advanced - 3–5 days)**: Complete framework for high-risk/regulatory domains
- Full historical context analysis
- Advanced bias detection
- Regulatory compliance validation

### Domain Adaptability
* **Healthcare:** Focus on clinical measurement bias and equal opportunity.
* **Finance:** Focus on regulatory compliance and demographic parity.
* **Classification:** Use confusion matrix parity.
* **Regression:** Use bounded group loss or R-squared disparity.

## 4. Glossary
| Term | Definition |
|---|---|
| **HCAT** | Historical Context Assessment Tool: Stage 1, which documents historical discrimination patterns relevant to the system's domain and turns them into a risk matrix. |
| **FDST** | Fairness Definition Selection Tool: Stage 2, which selects the fairness definition(s) the system must satisfy and records the trade-offs. |
| **BSIT** | Bias Source Identification Tool: Stage 3, which locates where bias enters the ML lifecycle (data, labels, model, evaluation, deployment). |
| **Fairness Metrics Tool** | Stage 4, which calculates disparities with confidence levels and gives a pass/fail decision. |
| **Demographic parity** | Positive-outcome rates are equal across groups. |
| **Equal opportunity** | True-positive rates are equal across groups. |
| **Equalized odds** | Both true-positive and false-positive rates are equal across groups. |
| **Predictive parity** | Precision (positive predictive value) is equal across groups. |
| **Disparate impact ratio** | Positive-outcome rate of the disadvantaged group divided by that of the advantaged group; values below 0.8 are a common warning threshold (the "four-fifths rule"). |
| **Bounded group loss** | A regression fairness criterion: the loss for every group must stay below a set bound. |
| **Intersectional analysis** | Evaluating fairness for combinations of attributes (e.g. gender × age), not only for each attribute alone. |
| **Red Zone** | A disparity above 15%, which requires senior review before deployment. |

---

> **Not legal advice.** Regulatory references are for orientation only; confirm obligations with qualified counsel.
