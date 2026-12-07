

# ISO/IEC 42001 – AI Governance for an IT Service Desk

*A practical case study applying ISO/IEC 42001:2023 and the NIST AI Risk Management Framework (AI RMF 1.0) to an AI-powered IT Service Desk.*

---

## 1. Introduction

Artificial Intelligence (AI) is transforming how organisations operate, automate processes and make decisions. However, adopting AI without appropriate governance can introduce risks relating to accuracy, accountability, data privacy, security and business continuity.

This case study explores how an organisation can apply **ISO/IEC 42001:2023** and the **NIST AI Risk Management Framework (AI RMF 1.0)** to govern an AI-powered IT Service Desk.

### Project objectives

This case study demonstrates how an organisation can:

- Establish an Artificial Intelligence Management System (AIMS).
- Identify and manage AI-related risks.
- Define governance responsibilities and accountability.
- Introduce appropriate controls and human oversight.
- Monitor AI performance and continually improve governance.

---

## 2. Business Scenario – GlobalTech Services Ltd.

*GlobalTech Services Ltd. is a fictional organisation used for this learning case study.*

GlobalTech introduces a third-party AI-powered IT Service Desk platform to:

- Automatically classify and prioritise incidents.
- Recommend solutions using historical tickets and knowledge articles.
- Assign tickets to appropriate support teams.
- Identify recurring incidents and potential service disruptions.

**The business challenge:** Improve operational efficiency while ensuring that AI remains reliable, secure, accountable and subject to appropriate human oversight.

---

## 3. Understanding the Two Frameworks

### ISO/IEC 42001:2023 – AI Management System

ISO/IEC 42001 provides requirements for establishing, implementing, maintaining and continually improving an Artificial Intelligence Management System.

It focuses on:

- Leadership and organisational accountability.
- AI policies and governance.
- Risk assessment and treatment.
- Operational controls.
- Performance evaluation and continual improvement.

### NIST AI Risk Management Framework (AI RMF 1.0)

The NIST AI RMF provides a practical, risk-based approach to identifying, assessing and managing AI risks.

It is organised around four core functions:

| Function | What it means |
|---|---|
| GOVERN | Establish AI governance, accountability, policies and risk culture. |
| MAP | Understand the AI system, its context, stakeholders and potential risks. |
| MEASURE | Assess and monitor AI risks, performance and trustworthiness. |
| MANAGE | Prioritise risks, implement controls and monitor risk treatment. |

### How the frameworks complement each other

- **ISO/IEC 42001** establishes the organisational management system for AI governance.
- **NIST AI RMF** provides a practical approach to managing AI risks within that governance structure.

**In practice – GlobalTech**

GlobalTech uses ISO/IEC 42001 to establish its AI governance structure and management processes. It applies the NIST AI RMF functions to assess risks such as incorrect incident classification, customer information exposure and inaccurate AI recommendations.

*The frameworks complement each other; they are not interchangeable, and their requirements do not map one-to-one.*

[Explore the official NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)

---

# 4. Understanding ISO/IEC 42001 – Clauses 4 to 10

The seven main clauses establish the requirements for an organisation's AI Management System.

## Clause 4 – Context of the Organisation

### What does it mean?

Before introducing AI, an organisation must understand its business environment, internal and external factors, interested parties and the scope of its AI Management System (AIMS).

### Why does it matter?

AI governance cannot be designed in isolation. It must reflect the organisation's business objectives, operational environment, stakeholders and potential risks.

### In practice – GlobalTech

Before deploying its AI Service Desk, GlobalTech evaluates:

- Existing IT Service Management processes.
- Ticket data quality.
- Employee readiness and competence.
- Vendor dependencies.
- Security and privacy requirements.
- Stakeholder expectations.

**Example:** If historical ticket data is incomplete, the AI may incorrectly classify critical incidents, resulting in delayed escalation and SLA breaches.

<details>
<summary><strong>**Explore further – Subclauses 4.1 to 4.4** (Click to expand)</strong></summary>

**4.1 – Understanding the organisation and its context**

Identify internal and external factors that can influence the AIMS.

- Internal factors: Data quality, employee competence, existing processes and governance maturity.
- External factors: Privacy requirements, cybersecurity threats, vendor dependencies and technological changes.

**4.2 – Needs and expectations of interested parties**

Identify relevant stakeholders and understand their expectations.

*Example:* Employees expect reliable support, management expects service performance, and security teams expect appropriate protection of organisational data.

**4.3 – Determining the scope of the AIMS**

Define which AI systems, teams, activities and processes fall within the management system.

*Example:* GlobalTech includes AI procurement, implementation, operation, monitoring, incident management and retirement within its proposed scope.

**4.4 – Artificial Intelligence Management System**

Establish, implement, maintain and continually improve the AIMS, including its necessary processes and interactions.

*Example:* GlobalTech establishes an AI policy, risk management procedures, operational controls, performance reviews and improvement processes.

> **Key takeaway:** Understand the organisation and its environment before deciding how AI should be governed.
</details>
---

## Clause 5 – Leadership

### What does it mean?

Top management must demonstrate commitment to responsible AI by establishing an AI policy, assigning responsibilities and ensuring that AI governance is aligned with business objectives.

### Why does it matter?

AI governance cannot be left entirely to the IT or AI teams. Leadership must provide direction, accountability and the resources needed to manage AI-related risks.

### In practice – GlobalTech

GlobalTech's leadership:

- Approves an AI Governance Policy.
- Assigns ownership across IT Operations, Information Security and vendor management.
- Defines who can approve, monitor or restrict the AI system.
- Reviews significant AI risks and governance performance.

**Example:** If the AI repeatedly misclassifies critical incidents, the organisation must have clearly defined ownership and escalation authority to investigate the issue and decide whether the affected AI function should be restricted.

<details>
<summary><strong>** Explore further – Subclauses 5.1 to 5.3**(Click to expand)</strong></summary>

**5.1 – Leadership and commitment**

Top management must ensure the AIMS is established, supported and integrated into organisational processes.

*Example:* Senior management reviews AI-related risks, provides resources and ensures governance controls are followed.

**5.2 – AI Policy**

Establish an AI policy that provides direction for responsible AI use.

The policy should address the organisation's commitment to:

- Responsible and controlled AI use.
- Risk management and regulatory obligations.
- Human oversight and accountability.
- Continual improvement of the AIMS.

*Example:* GlobalTech's policy requires human validation of AI-generated recommendations before they are used for critical incident resolution.

**5.3 – Organisational roles, responsibilities and authorities**

Define who is responsible and accountable for AI governance activities.

| Role | Responsibility |
|---|---|
| Senior management | Overall AIMS oversight and direction. |
| IT Service Manager | Operational performance and incident escalation. |
| Information Security | Security risk assessment and controls. |
| AI vendor | Platform support and agreed technical obligations. |
| Service Desk agents | Validate recommendations and report AI-related issues. |

> **Key takeaway:** Responsible AI needs visible leadership, clear accountability and defined ownership.
</details>
---

## Clause 6 – Planning

### What does it mean?

An organisation must identify AI-related risks and opportunities, decide how to address them, establish measurable AI objectives and plan changes to the AI Management System.

### Why does it matter?

Identifying risks before they become incidents helps an organisation protect service quality, customer information and business continuity. Planning also ensures that AI adoption delivers measurable business value.

### In practice – GlobalTech

Before deploying the AI Service Desk, GlobalTech assesses risks such as:

- Incorrect incident classification.
- Exposure of customer information.
- Inaccurate AI recommendations.
- Dependency on the third-party vendor.

It then defines controls, assigns risk owners and establishes performance objectives.

**Example:** GlobalTech sets an illustrative target of at least 95% incident classification accuracy, subject to baseline testing, and requires human validation of all critical incident classifications.

<details>
<summary><strong>** Explore further – Subclauses 6.1 to 6.3**(Click to expand)</strong></summary>

**6.1 – Actions to address risks and opportunities**

Identify, assess and treat AI-related risks and opportunities.

*Example risk register:*

| Risk | Potential impact | Planned control |
|---|---|---|
| Incorrect incident classification | Delayed escalation and SLA breaches | Human validation and classification reviews |
| Customer information exposure | Privacy and security incidents | Access controls and data protection measures |
| Incorrect AI recommendations | Unsuccessful resolution or service disruption | Agent validation and escalation |
| Vendor service interruption | Reduced Service Desk availability | Vendor continuity and fallback arrangements |

**6.2 – AI objectives and planning to achieve them**

Set measurable objectives that support responsible AI use and business goals.

*Illustrative objectives:*

- Achieve at least 95% incident classification accuracy.
- Ensure 100% human validation of critical incident classifications.
- Review AI performance and related incidents monthly.
- Ensure material AI changes are assessed and approved before production deployment.

*These are proposed targets for the fictional scenario, not targets prescribed by ISO/IEC 42001.*

**6.3 – Planning of changes**

Assess and control changes that could affect the AIMS or the AI system.

*Example:* Before introducing a new AI model or changing ticket prioritisation logic, GlobalTech assesses the impact, tests the change, obtains approval and monitors performance after deployment.

> **Key takeaway:** Identify risks, establish measurable objectives and control changes before they affect business operations.
</details>
---

## Clause 7 – Support

### What does it mean?

An organisation must provide the resources, skills, awareness, communication and documented information needed to establish and maintain its AI Management System.

### Why does it matter?

Even a well-designed AI system can fail if employees do not understand how to use it, recognise its limitations or report problems. Governance must be supported by competent people and reliable processes.

### In practice – GlobalTech

GlobalTech trains Service Desk agents to:

- Validate AI recommendations.
- Recognise incorrect classifications.
- Override unsuitable suggestions.
- Escalate AI-related issues.

It also ensures that teams responsible for security, privacy and vendor management have the necessary knowledge and resources.

**Example:** An agent receives an AI-generated solution that could expose customer information. The agent must know not to follow the recommendation blindly and must report the concern through the defined process.

<details>
<summary><strong>** Explore further – Subclauses 7.1 to 7.5**(Click to expand)</strong></summary>

**7.1 – Resources**

Provide the people, infrastructure, tools, time and expertise required to operate the AIMS.

*Example:* GlobalTech allocates IT Operations, Information Security and vendor management resources to oversee the AI platform.

**7.2 – Competence**

Ensure that people performing AI-related activities have the necessary skills and training.

*Example:* Service Desk agents are trained to validate AI recommendations, identify errors and escalate potential risks.

**7.3 – Awareness**

Ensure employees understand the AI policy, their responsibilities and the implications of their work.

*Example:* Agents are made aware that AI recommendations are advisory and do not replace established major incident procedures.

**7.4 – Communication**

Determine what AI-related information needs to be communicated, when, to whom and how.

*Example:* AI performance concerns are communicated to IT management, while security or privacy incidents are escalated to the relevant teams.

**7.5 – Documented information**

Maintain the documented information required by the AIMS and retain appropriate evidence that processes are being followed.

*Examples include:*

- AI policy and governance procedures.
- AI risk assessments and treatment plans.
- Employee training records.
- Vendor assessments and agreements.
- AI performance reports and incident records.

> **Key takeaway:** Responsible AI depends on competent people, adequate resources, clear communication and documented evidence.
</details>
---

## Clause 8 – Operation

### What does it mean?

An organisation must put its AI governance plans into practice by establishing operational controls, managing AI-related risks and controlling activities throughout the AI system lifecycle.

### Why does it matter?

Policies and risk assessments are not enough on their own. Governance must translate into day-to-day controls covering AI deployment, use, monitoring, changes and incidents.

### In practice – GlobalTech

GlobalTech establishes operational controls for:

- Procuring and configuring the AI Service Desk.
- Testing and approving the platform before deployment.
- Defining human oversight requirements.
- Monitoring AI performance.
- Reporting AI-related incidents.
- Approving changes to the platform.

**Example:** During a major network outage, the AI incorrectly classifies several critical tickets as low priority. Service Desk agents follow the established major incident process, override the AI classifications and escalate the issue. The AI failure is recorded for investigation and corrective action.

<details>
<summary><strong>** Explore further – Subclauses 8.1 to 8.4**(Click to expand)</strong></summary>

**8.1 – Operational planning and control**

Plan, implement and control the processes needed to meet AIMS requirements and implement the actions identified during planning.

*Example:* GlobalTech defines approval requirements, testing procedures, human oversight and monitoring responsibilities before the AI platform goes live.

**8.2 – AI risk assessment**

Perform AI risk assessments at planned intervals and when significant changes occur, in accordance with the organisation's risk assessment process.

*Example:* GlobalTech reassesses the risks when the vendor introduces a new AI model or when the platform begins processing additional categories of customer information.

**8.3 – AI risk treatment**

Implement the risk treatment plan and retain appropriate documented information about the results.

*Example:* To address incorrect critical incident classification, GlobalTech implements human validation, escalation controls and periodic accuracy reviews.

**8.4 – AI system impact assessment**

Assess the potential consequences of the AI system for individuals, groups and society, as appropriate to its intended use and context.

*Example:* GlobalTech considers whether incorrect recommendations, inappropriate access to ticket information or automated prioritisation could adversely affect employees, customers or service availability.

> **Key takeaway:** Turn governance plans into operational controls and ensure AI risks are managed throughout the system lifecycle.
</details>
---

## Clause 9 – Performance Evaluation

### What does it mean?

An organisation must monitor, measure, analyse and evaluate the performance of its AI Management System. It must also conduct internal audits and management reviews to determine whether governance arrangements are effective.

### Why does it matter?

Having AI policies and controls does not automatically mean they are working. Organisations need measurable evidence to understand whether AI is performing as expected, risks are being controlled and business objectives are being achieved.

### In practice – GlobalTech

GlobalTech establishes a monthly AI performance review covering:

- Incident classification accuracy.
- Critical incident human validation.
- AI-related incidents.
- Security concerns.
- Compliance with change approval requirements.

It also conducts internal audits and presents significant findings to senior management.

**Example:** The AI platform has a classification accuracy target of 95%, but monthly monitoring shows only 92%. GlobalTech investigates the gap, identifies contributing factors and agrees on corrective actions.

<details>
<summary><strong>**Explore further – Subclauses 9.1 to 9.3**(Click to expand)</strong></summary>

**9.1 – Monitoring, measurement, analysis and evaluation**

Determine what needs to be monitored and measured, how it will be evaluated and when results will be reviewed.

*Example – Illustrative AI performance dashboard:*

| Performance measure | Target | Actual |
|---|---:|---:|
| Incident classification accuracy | 95% | 92% |
| Critical incident human validation | 100% | 100% |
| AI-related incident reviews completed | 100% | 95% |
| Material AI changes approved before deployment | 100% | 100% |

*These figures are illustrative and would need to be validated against operational baselines.*

**9.2 – Internal audit**

Conduct internal audits at planned intervals to determine whether the AIMS conforms to the organisation's own requirements and applicable ISO/IEC 42001 requirements, and whether it is effectively implemented and maintained.

*Example:* An internal audit checks whether AI risk assessments are current, employees have completed required training, critical incidents receive human validation and changes follow the approval process.

**9.3 – Management review**

Top management reviews the AIMS at planned intervals to ensure its continuing suitability, adequacy and effectiveness.

*Example:* GlobalTech's management reviews AI performance, audit findings, risk trends, incidents, stakeholder feedback and improvement opportunities, then decides whether additional controls or resources are required.

> **Key takeaway:** Measure AI performance, independently check governance controls and ensure leadership reviews the results.
</details>
---

## Clause 10 – Improvement

### What does it mean?

An organisation must continually improve its AI Management System and address nonconformities through corrective action.

### Why does it matter?

AI systems, business needs and risks evolve. Organisations must learn from failures, address their root causes and strengthen governance rather than simply correcting individual incidents.

### In practice – GlobalTech

GlobalTech reviews:

- AI-related incidents.
- Audit findings.
- Performance gaps.
- Employee feedback.
- Opportunities to improve governance controls.

When an AI-related failure occurs, it corrects the immediate issue, investigates the root cause and implements actions to prevent recurrence.

**Example:** The AI repeatedly assigns critical network incidents a low priority. GlobalTech corrects the affected tickets, investigates the underlying cause, improves the classification controls and validates the changes before continuing normal use.


<details>
<summary><strong>**Explore further – Subclauses 10.1 to 10.2**(Click to expand)</strong></summary>

**10.1 – Continual improvement**

Continually improve the suitability, adequacy and effectiveness of the AIMS.

*Example:* GlobalTech uses performance trends, employee feedback, audit results and lessons learned from AI incidents to strengthen its governance controls.

**10.2 – Nonconformity and corrective action**

When a nonconformity occurs, the organisation must:

- Respond to it and control and correct it.
- Investigate its cause.
- Determine whether similar issues exist.
- Implement corrective action.
- Review the effectiveness of the action taken.

*Example – Incorrect AI incident classification:*

| Step | GlobalTech's action |
|---|---|
| Issue | AI repeatedly misclassifies critical incidents. |
| Correction | Service Desk agents manually correct affected tickets and escalate them. |
| Root cause investigation | Identify gaps in historical training data and classification rules. |
| Corrective action | Improve data quality, update controls and introduce additional validation. |
| Effectiveness review | Monitor performance to confirm the issue has been addressed and does not recur. |

> **Key takeaway:** Correct the problem, address its root cause and continually improve the AI governance framework.
</details>
---

# 5. Understanding Annex A and Annex B

The main clauses establish the AI Management System requirements. Annex A and Annex B help organisations translate those requirements into practical controls.

### Annex A – Reference controls

Annex A provides a set of reference controls that organisations consider when addressing AI-related risks.

Examples of control areas include:

- AI policies.
- Internal organisation.
- Resources for AI systems.
- AI system impact assessment.
- Data management.
- Information for interested parties.

**In practice – GlobalTech**

GlobalTech considers the relevant reference controls based on its AI risk assessment and organisational requirements.

The organisation selects applicable controls rather than automatically applying every control. It documents applicable controls, justifications and implementation status in its Statement of Applicability (SoA).

### Annex B – Implementation guidance

Annex B provides guidance on implementing the controls listed in Annex A.

**In practice – GlobalTech**

If GlobalTech identifies a need for stronger data management controls, Annex B helps guide how those controls can be put into practice.

### How Annex A and Annex B work together

| Annex | Purpose | Key question |
|---|---|---|
| Annex A | Reference controls | Which controls should we consider? |
| Annex B | Implementation guidance | How can we implement those controls? |

> **In simple terms:** Annex A identifies the controls to consider; Annex B provides guidance on implementing them.

---

# 6. Bringing the Seven Clauses Together

ISO/IEC 42001 provides a structured approach to governing AI across the organisation.

| Clause | Governance focus |
|---|---|
| 4 – Context | Understand the organisation and its environment. |
| 5 – Leadership | Establish direction, commitment and accountability. |
| 6 – Planning | Identify risks and define objectives. |
| 7 – Support | Provide people, skills and resources. |
| 8 – Operation | Implement governance controls. |
| 9 – Performance Evaluation | Monitor, audit and review effectiveness. |
| 10 – Improvement | Correct issues and continually improve. |

### Overall takeaway

Responsible AI is not a one-time implementation activity. It is an ongoing management commitment involving leadership, people, processes, risk management, operational controls and continual improvement.

By combining ISO/IEC 42001 with the NIST AI RMF, organisations can establish a structured AI governance system while applying a practical, risk-based approach to responsible AI adoption.

---

# 7. References and Further Reading

The following official resources provide further information about the frameworks covered in this case study.

1. [ISO/IEC 42001:2023 – Artificial Intelligence Management System](https://www.iso.org/standard/81230.html)

2. [NIST AI Risk Management Framework (AI RMF 1.0) – Official publication](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)

3. [NIST AI RMF 1.0 – Full Publication (PDF)](https://doi.org/10.6028/NIST.AI.100-1)

4. [NIST AI RMF Playbook – Practical implementation guidance](https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook)

---

## Portfolio Note

GlobalTech Services Ltd. and the operational examples in this case study are fictional and are provided for learning and demonstration purposes.

This case study illustrates an understanding of AI governance frameworks and their practical application. It does not claim that an organisation has been certified or that an actual AIMS audit has been conducted.

