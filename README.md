# ISO 42001 AI Service Desk governance case study
A practical case study applying ISO/IEC 42001 and the NIST AI RMF to an AI-powered IT Service Desk.

The case study explores responsible AI adoption through organisational governance, risk management, accountability and continual improvement.

Introduction

AI is transforming how organisations operate, automate processes and make decisions. However, adopting AI without appropriate governance can introduce risks relating to accuracy, accountability, data privacy, security and business continuity.

This case study explores how an organisation can apply ISO/IEC 42001:2023 and the NIST AI Risk Management Framework (AI RMF) to govern an AI-powered IT Service Desk.

The business scenario

GlobalTech Services Ltd. (fictional) introduces a third-party AI-powered IT Service Desk platform to:

Automatically classify and prioritise incidents.

Recommend solutions using historical tickets and knowledge articles.

Assign tickets to appropriate support teams.

Identify recurring incidents and potential service disruptions.

The challenge is to achieve operational efficiency while ensuring that AI remains reliable, secure, accountable and subject to appropriate human oversight.

Integrating ISO/IEC 42001 with the NIST AI RMF(https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook?utm_source=chatgpt.com)

Both frameworks support responsible AI, but they serve different purposes.

Framework

Primary focus

ISO/IEC 42001:2023

Establishes an organisation-wide AI Management System with leadership, policies, responsibilities, controls and continual improvement.

NIST AI RMF 1.0

Provides a practical framework for identifying, assessing, measuring and managing AI risks.

How NIST AI RMF works

The NIST AI RMF is organised around four core functions:

GOVERN: Establish AI governance, accountability, policies and risk culture.

MAP: Understand the AI system, its context, stakeholders and potential risks.

MEASURE: Assess and monitor AI risks, performance and trustworthiness.

MANAGE: Prioritise risks, implement controls and monitor risk treatment.

In practice – GlobalTech

GlobalTech uses ISO/IEC 42001 to establish its AI governance structure and management processes. It applies the NIST AI RMF functions to assess risks such as incorrect incident classification, customer information exposure and inaccurate AI recommendations.

The frameworks complement each other; they are not interchangeable, and their requirements do not map one-to-one.

Official NIST AI Risk Management Framework

Understanding ISO/IEC 42001 – The Seven Main Clauses

Clause 4 – Context of the Organisation

What does it mean?

Before introducing AI, an organisation must understand its business environment, internal and external factors, interested parties and the scope of its AI Management System (AIMS).

Why does it matter?

AI governance cannot be designed in isolation. It must reflect the organisation's business objectives, operational environment, stakeholders and potential risks.

In practice – GlobalTech

Before deploying its AI Service Desk, GlobalTech evaluates its existing ITSM processes, ticket data quality, employee readiness, vendor dependencies, security requirements and stakeholder expectations.

Example: If historical ticket data is incomplete, the AI may incorrectly classify critical incidents, resulting in delayed escalation and SLA breaches.

<details>
<summary><strong>Explore further – Clauses 4.1 to 4.4</strong></summary>

4.1 – Understanding the organisation and its context

Identify internal and external factors that can influence the AIMS.

Internal: Data quality, employee competence, existing processes and governance maturity.

External: Privacy requirements, cybersecurity threats, vendor dependencies and technological changes.

4.2 – Needs and expectations of interested parties

Identify stakeholders and understand their relevant expectations.

Example: Employees expect reliable support, management expects service performance, and security teams expect appropriate protection of organisational data.

4.3 – Determining the scope of the AIMS

Define which AI systems, teams, activities and processes fall within the management system.

Example: GlobalTech includes AI procurement, implementation, operation, monitoring, incident management and retirement within its proposed scope.

4.4 – Artificial Intelligence Management System

Establish, implement, maintain and continually improve the AIMS, including its necessary processes and interactions.

Example: GlobalTech establishes an AI policy, risk management procedures, operational controls, performance reviews and improvement processes.

</details>

Key takeaway: Understand the organisation and its environment before deciding how AI should be governed.

Clause 5 – Leadership

What does it mean?

Top management must demonstrate commitment to responsible AI by establishing an AI policy, assigning responsibilities and ensuring that AI governance is aligned with business objectives.

Why does it matter?

AI governance cannot be left entirely to the IT or AI teams. Leadership must provide direction, accountability and the resources needed to manage AI-related risks.

In practice – GlobalTech

GlobalTech's leadership approves an AI Governance Policy, assigns ownership across IT Operations, Information Security and the AI vendor management teams, and defines who can approve, monitor or restrict the AI system.

Example: If the AI repeatedly misclassifies critical incidents, the organisation must have clearly defined ownership and escalation authority to investigate the issue and decide whether the affected AI function should be restricted.

<details>
<summary><strong>Explore further – Clauses 5.1 to 5.3</strong></summary>

5.1 – Leadership and commitment

Top management must ensure the AIMS is established, supported and integrated into the organisation's processes.

Example: Senior management reviews AI-related risks, provides resources and ensures that governance controls are followed.

5.2 – AI Policy

Establish an AI policy that provides direction for responsible AI use.

It should address the organisation's commitment to:

Responsible and controlled AI use.

Risk management and regulatory obligations.

Human oversight and accountability.

Continual improvement of the AIMS.

Example: GlobalTech's policy requires human validation of AI-generated recommendations before they are used for critical incident resolution.

5.3 – Organisational roles, responsibilities and authorities

Define who is responsible and accountable for AI governance activities.

Example:

Senior management: Overall AIMS oversight and direction.

IT Service Manager: Operational performance and incident escalation.

Information Security: Security risk assessment and controls.

AI vendor: Platform support and agreed technical obligations.

Service Desk agents: Validate recommendations and report AI-related issues.

</details>

Key takeaway: Responsible AI needs visible leadership, clear accountability and defined ownership.

Clause 6 – Planning

What does it mean?

An organisation must identify AI-related risks and opportunities, decide how to address them, establish measurable AI objectives and plan changes to the AI Management System.

Why does it matter?

Identifying risks before they become incidents helps an organisation protect service quality, customer information and business continuity. Planning also ensures that AI adoption delivers measurable business value.

In practice – GlobalTech

Before deploying the AI Service Desk, GlobalTech assesses risks such as incorrect incident classification, exposure of customer information, inaccurate recommendations and dependency on the third-party vendor.

It then defines controls, assigns risk owners and establishes performance objectives.

Example: GlobalTech sets an illustrative target of at least 95% incident classification accuracy, subject to baseline testing, and requires human validation of all critical incident classifications.

<details>
<summary><strong>Explore further – Clauses 6.1 to 6.3</strong></summary>

6.1 – Actions to address risks and opportunities

Identify, assess and treat AI-related risks and opportunities.

Example risk register:

Risk

Potential impact

Planned control

Incorrect incident classification

Delayed escalation and SLA breaches

Human validation and classification reviews

Customer information exposure

Privacy and security incidents

Access controls and data protection measures

Incorrect AI recommendations

Unsuccessful resolution or service disruption

Agent validation and escalation

Vendor service interruption

Reduced Service Desk availability

Vendor continuity and fallback arrangements

6.2 – AI objectives and planning to achieve them

Set measurable objectives that support responsible AI use and business goals.

Illustrative objectives:

Achieve at least 95% incident classification accuracy.

Ensure 100% human validation of critical incident classifications.

Review AI performance and related incidents monthly.

Ensure material AI changes are assessed and approved before production deployment.

These are proposed targets for the fictional scenario, not targets prescribed by ISO/IEC 42001.

6.3 – Planning of changes

Assess and control changes that could affect the AIMS or the AI system.

Example: Before introducing a new AI model or changing ticket prioritisation logic, GlobalTech assesses the impact, tests the change, obtains approval and monitors its performance after deployment.

</details>

Key takeaway: Identify risks, establish measurable objectives and control changes before they affect business operations.

Clause 7 – Support

What does it mean?

An organisation must provide the resources, skills, awareness, communication and documented information needed to establish and maintain its AI Management System.

Why does it matter?

Even a well-designed AI system can fail if employees do not understand how to use it, recognise its limitations or report problems. Governance must be supported by competent people and reliable processes.

In practice – GlobalTech

GlobalTech trains Service Desk agents to validate AI recommendations, recognise incorrect classifications, override unsuitable suggestions and escalate AI-related issues. It also ensures that the teams responsible for security, privacy and vendor management have the necessary knowledge and resources.

Example: An agent receives an AI-generated solution that could expose customer information. The agent must know not to follow the recommendation blindly and must report the concern through the defined process.

<details>
<summary><strong>Explore further – Clauses 7.1 to 7.5</strong></summary>

7.1 – Resources

Provide the people, infrastructure, tools, time and expertise required to operate the AIMS.

Example: GlobalTech allocates IT Operations, Information Security and vendor management resources to oversee the AI platform.

7.2 – Competence

Ensure that people performing AI-related activities have the necessary skills and training.

Example: Service Desk agents are trained to validate AI recommendations, identify errors and escalate potential risks.

7.3 – Awareness

Ensure employees understand the AI policy, their responsibilities and the implications of their work.

Example: Agents are made aware that AI recommendations are advisory and do not replace established major incident procedures.

7.4 – Communication

Determine what AI-related information needs to be communicated, when, to whom and how.

Example: AI performance concerns are communicated to IT management, while security or privacy incidents are escalated to the relevant teams.

7.5 – Documented information

Maintain the documented information required by the AIMS and retain appropriate evidence that processes are being followed.

Examples include:

AI policy and governance procedures.

AI risk assessments and treatment plans.

Employee training records.

Vendor assessments and agreements.

AI performance reports and incident records.

</details>

Key takeaway: Responsible AI depends on competent people, adequate resources, clear communication and documented evidence.

Clause 8 – Operation

What does it mean?

An organisation must put its AI governance plans into practice by establishing operational controls, managing AI-related risks and controlling activities throughout the AI system lifecycle.

Why does it matter?

Policies and risk assessments are not enough on their own. Governance must translate into day-to-day controls covering AI deployment, use, monitoring, changes and incidents.

In practice – GlobalTech

GlobalTech establishes operational controls for procuring, configuring, testing, deploying and monitoring its AI Service Desk. It defines when human validation is required, how AI-related incidents are reported and how changes to the platform are approved.

Example: During a major network outage, the AI incorrectly classifies several critical tickets as low priority. Service Desk agents follow the established major incident process, override the AI classifications and escalate the issue. The AI failure is recorded for investigation and corrective action.

<details>
<summary><strong>Explore further – Clauses 8.1 to 8.4</strong></summary>

8.1 – Operational planning and control

Plan, implement and control the processes needed to meet AIMS requirements and implement the actions identified during planning.

Example: GlobalTech defines approval requirements, testing procedures, human oversight and monitoring responsibilities before the AI platform goes live.

8.2 – AI risk assessment

Perform AI risk assessments at planned intervals and when significant changes occur, in accordance with the organisation's risk assessment process.

Example: GlobalTech reassesses the risks when the vendor introduces a new AI model or when the platform begins processing additional categories of customer information.

8.3 – AI risk treatment

Implement the risk treatment plan and retain appropriate documented information about the results.

Example: To address incorrect critical incident classification, GlobalTech implements human validation, escalation controls and periodic accuracy reviews.

8.4 – AI system impact assessment

Assess the potential consequences of the AI system for individuals, groups and society, as appropriate to its intended use and context.

Example: GlobalTech considers whether incorrect recommendations, inappropriate access to ticket information or automated prioritisation could adversely affect employees, customers or service availability.

</details>

Key takeaway: Turn governance plans into operational controls and ensure AI risks are managed throughout the system lifecycle.

Clause 9 – Performance Evaluation

What does it mean?

An organisation must monitor, measure, analyse and evaluate the performance of its AI Management System. It must also conduct internal audits and management reviews to determine whether governance arrangements are effective.

Why does it matter?

Having AI policies and controls does not automatically mean they are working. Organisations need measurable evidence to understand whether AI is performing as expected, risks are being controlled and business objectives are being achieved.

In practice – GlobalTech

GlobalTech establishes a monthly AI performance review covering incident classification accuracy, critical incident validation, AI-related incidents, security concerns and compliance with change approval requirements.

It also conducts internal audits and presents significant findings to senior management.

Example: The AI platform has a classification accuracy target of 95%, but monthly monitoring shows only 92%. GlobalTech investigates the gap, identifies contributing factors and agrees on corrective actions.

<details>
<summary><strong>Explore further – Clauses 9.1 to 9.3</strong></summary>

9.1 – Monitoring, measurement, analysis and evaluation

Determine what needs to be monitored and measured, how it will be evaluated and when results will be reviewed.

Example – Illustrative AI performance dashboard:

Performance measure

Target

Actual

Incident classification accuracy

95%

92%

Critical incident human validation

100%

100%

AI-related incident reviews completed

100%

95%

Material AI changes approved before deployment

100%

100%

These figures are illustrative and would need to be validated against operational baselines.

9.2 – Internal audit

Conduct internal audits at planned intervals to determine whether the AIMS conforms to the organisation's own requirements and the applicable ISO/IEC 42001 requirements, and whether it is effectively implemented and maintained.

Example: An internal audit checks whether AI risk assessments are current, employees have completed required training, critical incidents receive human validation and changes follow the approval process.

9.3 – Management review

Top management reviews the AIMS at planned intervals to ensure its continuing suitability, adequacy and effectiveness.

Example: GlobalTech's management reviews AI performance, audit findings, risk trends, incidents, stakeholder feedback and improvement opportunities, then decides whether additional controls or resources are required.

</details>

Key takeaway: Measure AI performance, independently check governance controls and ensure leadership reviews the results.

Clause 10 – Improvement

What does it mean?

An organisation must continually improve its AI Management System and address nonconformities through corrective action.

Why does it matter?

AI systems, business needs and risks evolve. Organisations must learn from failures, address their root causes and strengthen governance rather than simply correcting individual incidents.

In practice – GlobalTech

GlobalTech reviews AI-related incidents, audit findings, performance gaps and employee feedback to identify opportunities to improve its governance framework.

When an AI-related failure occurs, it corrects the immediate issue, investigates the root cause and implements actions to prevent recurrence.

Example: The AI repeatedly assigns critical network incidents a low priority. GlobalTech corrects the affected tickets, investigates the underlying cause, improves the classification controls and validates the changes before continuing normal use.

<details>
<summary><strong>Explore further – Clauses 10.1 to 10.2</strong></summary>

10.1 – Continual improvement

Continually improve the suitability, adequacy and effectiveness of the AIMS.

Example: GlobalTech uses performance trends, employee feedback, audit results and lessons learned from AI incidents to strengthen its governance controls.

10.2 – Nonconformity and corrective action

When a nonconformity occurs, the organisation must respond to it, control and correct it, investigate its cause, determine whether similar issues exist and implement corrective action. It must also review the effectiveness of the action taken.

Example:

Issue: AI repeatedly misclassifies critical incidents.

Correction: Service Desk agents manually correct the affected tickets and escalate them.

Root cause investigation: The team identifies gaps in historical training data and classification rules.

Corrective action: The organisation improves data quality, updates controls and introduces additional validation.

Effectiveness review: Performance is monitored to confirm that the issue has been addressed and does not recur.

</details>

Key takeaway: Correct the problem, address its root cause and continually improve the AI governance framework.

Understanding Annex A and Annex B

The main clauses establish the AI Management System requirements. Annex A and Annex B help organisations translate those requirements into practical controls.

Annex A – Reference controls

Annex A provides a set of reference controls that organisations consider when addressing AI-related risks.

Example: GlobalTech considers controls relating to AI policies, internal organisation, resources, AI system impact assessment, data management and information for interested parties.

The organisation selects controls based on its risk assessment and requirements, rather than automatically applying every control.

It documents the applicable controls, justifications and implementation status in a Statement of Applicability (SoA).

Annex B – Implementation guidance

Annex B provides guidance on implementing the controls listed in Annex A.

Example: If GlobalTech identifies a need for stronger data management controls, Annex B helps guide how those controls can be put into practice.

In simple terms:

Annex A helps answer: Which controls should we consider?

Annex B helps answer: How can we implement those controls?

Bringing the Seven Clauses Together

ISO/IEC 42001 provides a structured approach to governing AI across the organisation:

Clause

Governance focus

4 – Context

Understand the organisation and its environment

5 – Leadership

Establish direction, commitment and accountability

6 – Planning

Identify risks and define objectives

7 – Support

Provide people, skills and resources

8 – Operation

Implement governance controls

9 – Performance Evaluation

Monitor, audit and review effectiveness

10 – Improvement

Correct issues and continually improve

Overall takeaway

Responsible AI is not a one-time implementation activity. It is an ongoing management commitment involving leadership, people, processes, risk management, operational controls and continual improvement.

By combining ISO/IEC 42001 with the NIST AI RMF, organisations can establish a structured AI governance system while applying a practical, risk-based approach to responsible AI adoption.

References

[ISO/IEC 42001 – Official Standard](https://www.iso.org/standard/81230.html)

[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

[NIST AI RMF 1.0 – Full Publication (PDF)](https://doi.org/10.6028/NIST.AI.100-1)


Portfolio note: GlobalTech Services Ltd. and the operational examples in this case study are fictional and are provided for learning and demonstration purposes. The case study illustrates an understanding of the frameworks; it does not claim that an organisation has been certified or that an actual AIMS audit has been conducted.
