# **Kestrel Logistics Ltd – End-to-End GRC Business Case Study**

This project demonstrates an end-to-end **Governance, Risk, and Compliance (GRC)** assessment following a ransomware attack against Kestrel Logistics Ltd. It focuses on incident response, business continuity, data privacy, cloud security, third-party risk management, IT auditing, and executive risk reporting using internationally recognized cybersecurity frameworks.

## **Table of Contents**

- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## **Project Overview**

Kestrel Logistics Ltd is a Canadian freight and last-mile delivery company operating across Canada and the United States. The organization experienced a ransomware attack on September 12, 2026, resulting in significant operational disruption, potential personal data exposure, and financial and regulatory risks.

### **Organizational Profile**

- **Industry:** Logistics and transportation
- **Headquarters:** Ontario, Canada
- **Employees:** 420
- **Annual Revenue:** CAD $96 million
- **Daily Deliveries:** Approximately 35,000 parcels
- **Personal Data Records:** Approximately 2.6 million recipients
- **Third-Party Suppliers:** More than 70
- **IT Personnel:** 22 employees, including two security professionals
- **Service Level Agreement (SLA):** 99.5% platform availability

### **Project Objectives**

- Investigate the ransomware incident and reconstruct the incident timeline.
- Identify cybersecurity vulnerabilities and governance weaknesses.
- Assess potential personal data exposure and regulatory notification obligations.
- Conduct a **Business Impact Analysis (BIA)**.
- Establish business continuity and disaster recovery objectives.
- Conduct a **Data Protection Impact Assessment (DPIA)** for the AI route-planning vendor.
- Evaluate cloud security and shared responsibility.
- Perform a Third-Party Risk Management (TPRM) assessment.
- Assess internal controls against recognized cybersecurity frameworks.
- Develop an audit evidence log and corrective action plan.
- Establish Key Performance Indicators (KPIs) and Key Risk Indicators (KRIs).
- Develop an executive report and a 30-day remediation roadmap.

## **Network Topology**

The organization operates a cloud-hosted infrastructure that supports its logistics, dispatch, tracking, customer service, and delivery operations.

### **Infrastructure Components**

- **Cloud-Hosted Dispatch Platform:** Central system responsible for managing deliveries and dispatch operations.
- **Recipient Database:** Stores customer names, addresses, telephone numbers, and delivery photographs.
- **Production Servers:** Support critical business applications and operational services.
- **Backup Infrastructure:** Initially connected to the production network, exposing backups to the same ransomware attack.
- **Separate Cloud Account:** Contained a clean backup used to restore the affected platform.
- **Identity and Access Management System (IAM):** Manages employee accounts, administrator privileges, and authentication.
- **AI Route-Planning System:** External vendor platform responsible for delivery route optimization.
- **Driver Applications:** Provide drivers with delivery information and tracking capabilities.
- **Retailer Integrations:** Connect retail clients to the dispatch and tracking platform.
- **Operations Centre:** Provides 24/7 operational support.
- **Third-Party Integrations:** More than 70 suppliers connected to the business environment.

### **Identified Infrastructure Weaknesses**

- Insufficient network segmentation.
- Production and backup systems sharing the same network.
- Lack of immutable or offline backups.
- Multi-Factor Authentication (MFA) not enforced on administrator accounts.
- Active accounts belonging to former employees.
- Ineffective security alert escalation.
- Insufficient third-party access monitoring.

### **Recommended Network Architecture**

- Separate production, administration, and backup environments.
- Establish isolated and immutable backup infrastructure.
- Implement phishing-resistant MFA.
- Apply least-privilege access controls.
- Implement Privileged Access Management (PAM).
- Establish centralized logging and security monitoring.
- Restrict unauthorized lateral movement between network environments.
- Secure third-party integrations and API access.
- Establish 24/7 security alert monitoring and escalation.

**Note:** Specific IP addresses, subnet configurations, hardware models, and cloud service providers were not disclosed in the original case study.

## **Tools and Technologies**

### **Cybersecurity Frameworks and Standards**

- **NIST Cybersecurity Framework (CSF) 2.0**
- **NIST SP 800-61** – Incident Response Guidance
- **ISO/IEC 27001:2022** – Information Security Management System (ISMS)
- **ISO/IEC 27001:2022 Annex A** – Information Security Controls
- **ISO 22301:2019** – Business Continuity Management System (BCMS)
- **SOC 2 Type II** – Recommended third-party security assurance evidence

### **Regulatory and Privacy Frameworks**

- Personal Information Protection and Electronic Documents Act (PIPEDA)
- Quebec Law 25
- Alberta Personal Information Protection Act (PIPA)
- United States state data breach notification laws
- Data Processing Agreements (DPAs)
- Contractual security and privacy requirements

### **Security Technologies Assessed or Recommended**

- Cloud computing infrastructure
- Identity and Access Management (IAM)
- Multi-Factor Authentication (MFA)
- Privileged Access Management (PAM)
- Security logging and monitoring
- Network segmentation
- Immutable backup storage
- Point-in-time recovery
- Data encryption
- API access controls
- AI-powered route optimization

### **GRC Tools and Methodologies**

- Business Impact Analysis (BIA)
- Data Protection Impact Assessment (DPIA)
- Third-Party Risk Management (TPRM)
- Cloud Shared Responsibility Model
- Risk Register
- Risk Assessment Matrix
- Audit Evidence Log
- Corrective Action Plan
- Root Cause Analysis
- Incident Response Runbook
- Disaster Recovery Plan (DRP)
- Business Continuity Plan (BCP)
- Recovery Time Objective (RTO)
- Recovery Point Objective (RPO)
- RACI Matrix
- KPI and KRI Dashboard
- Executive Risk Reporting

## **Configuration Steps**

The following steps represent the assessment methodology and recommended remediation activities rather than configurations performed in a live production environment.

### **1. Organizational Context and Risk Identification**

1. Review the organization's business operations and critical assets.
2. Identify internal and external stakeholders.
3. Document regulatory, contractual, and operational requirements.
4. Identify cybersecurity threats and existing control weaknesses.
5. Assess the potential financial, operational, regulatory, and reputational impacts.

### **2. Incident Response Assessment**

1. Reconstruct the ransomware incident timeline.
2. Identify failures in security monitoring and escalation.
3. Assess incident containment and recovery procedures.
4. Identify potential initial access vulnerabilities.
5. Evaluate the organization's incident response capabilities.
6. Develop a standardized ransomware incident response runbook.
7. Assign incident response roles and responsibilities.

### **3. Regulatory and Privacy Assessment**

1. Identify applicable privacy and data protection requirements.
2. Evaluate the sensitivity of the affected personal information.
3. Assess the potential risk of harm to affected individuals.
4. Review regulatory and contractual notification requirements.
5. Recommend appointing a designated notification decision owner.
6. Establish a breach register and notification decision log.
7. Document preliminary notification recommendations for legal review.

### **4. Business Impact Analysis and Disaster Recovery**

1. Identify business-critical systems and operational dependencies.
2. Classify systems according to their business criticality.
3. Determine the Maximum Tolerable Period of Disruption (MTPD).
4. Establish recommended Recovery Time Objectives (RTOs).
5. Establish recommended Recovery Point Objectives (RPOs).
6. Recommend isolated and immutable backup solutions.
7. Develop disaster recovery testing procedures.
8. Recommend regular business continuity exercises.

### **5. Data Protection Impact Assessment**

1. Identify personal information processed by the AI route-planning vendor.
2. Assess data collection, processing, storage, and retention practices.
3. Evaluate privacy and cross-border data transfer risks.
4. Identify unnecessary personal information shared with the vendor.
5. Recommend data minimization and pseudonymization.
6. Recommend restrictions on secondary data usage and AI model training.
7. Document inherent risks, mitigating controls, and anticipated residual risks.

### **6. Cloud Security Assessment**

1. Review the Cloud Shared Responsibility Model.
2. Identify weaknesses in cloud infrastructure and access management.
3. Recommend MFA enforcement for administrator and remote access accounts.
4. Review backup isolation and recovery capabilities.
5. Recommend network segmentation.
6. Review security logging and monitoring practices.
7. Establish corrective actions for identified cloud security gaps.

### **7. Third-Party Risk Management**

1. Assess the organization's existing supplier management process.
2. Recommend creating a centralized vendor inventory.
3. Develop a vendor classification methodology based on operational criticality, data sensitivity, system access, and substitutability.
4. Establish four vendor risk tiers:
   - **Tier 1:** Critical Risk
   - **Tier 2:** High Risk
   - **Tier 3:** Moderate Risk
   - **Tier 4:** Low Risk
5. Define vendor security due diligence requirements.
6. Recommend contractual breach notification and audit rights.
7. Establish vendor monitoring and periodic reassessment requirements.

### **8. Internal Audit and Control Assessment**

1. Select applicable controls from NIST CSF 2.0 and ISO standards.
2. Review available case study evidence.
3. Assess the effectiveness of existing security controls.
4. Identify control deficiencies and supporting evidence requirements.
5. Assign severity ratings to audit findings.
6. Develop an audit evidence log.
7. Assign corrective action owners and remediation deadlines.
8. Establish procedures for verifying corrective action closure.

### **9. Cybersecurity Risk Assessment**

1. Identify key cybersecurity and business risks.
2. Assess each risk using a 5 × 5 likelihood and impact matrix.
3. Calculate risk scores using:

**Risk Score = Likelihood × Impact**

4\. Classify risks according to the following thresholds:

| Risk Score | Risk Rating |
| ---------- | ----------- |
| 1–5        | Low         |
| 6–11       | Medium      |
| 12–19      | High        |
| 20–25      | Critical    |

5. Prioritize risks according to severity and business impact.
6. Recommend appropriate risk treatment strategies.
7. Assign risk owners and establish monitoring requirements.

### **10. Executive Reporting and Remediation Roadmap**

1. Consolidate findings into an executive report.
2. Develop a KPI and KRI monitoring dashboard.
3. Identify decisions requiring board approval.
4. Establish a 30-day remediation roadmap.
5. Assign accountability for remediation activities.
6. Define evidence requirements for executive leadership and retail clients.
7. Recommend continuous monitoring and independent security assurance.

## **Results and Findings**

### **Incident Assessment Results**

- The ransomware attack resulted in **19 hours of operational downtime**.
- Approximately **26 hours of delivery data** required manual reconstruction.
- Attackers gained unauthorized access to a database containing approximately 2.6 million recipients' personal information.
- Data exfiltration was not confirmed.
- Production backups were encrypted alongside live systems.
- Security alerts were not escalated promptly.
- Regulatory notification responsibilities were not clearly established.
- Five major retail clients representing approximately CAD $57.6 million in annual revenue were exposed to service disruption risk.

### **Audit Findings**

A total of **10 key security and governance controls** were assessed using the available case study evidence.

| Control Assessed                              | Result        | Severity |
| --------------------------------------------- | ------------- | -------- |
| Backup and recovery                           | Fail          | Critical |
| Privileged access and MFA                     | Fail          | Critical |
| Former employee accounts                      | Fail          | High     |
| Security detection and alert escalation       | Fail          | High     |
| Incident response and notification governance | Fail          | High     |
| Business continuity and recovery planning     | Fail          | High     |
| Third-party supplier oversight                | Fail          | High     |
| Privacy governance and DPIA                   | Fail          | High     |
| Independent audit and board reporting         | Fail          | Medium   |
| Security capacity and monitoring coverage     | Not evidenced | Medium   |

**Audit Summary:**

- 9 failed controls
- 1 control not evidenced
- 2 critical findings
- 6 high-risk findings
- 2 medium-risk findings

### **Cybersecurity Risk Assessment Results**

| Risk                                             | Score | Rating   |
| ------------------------------------------------ | ----- | -------- |
| Repeat ransomware attack                         | 20    | Critical |
| Failure to meet recovery expectations            | 20    | Critical |
| Exposure of recipient personal data              | 20    | Critical |
| Misuse of privileged or former employee accounts | 20    | Critical |
| Delayed regulatory notification                  | 16    | High     |
| Third-party supplier compromise                  | 16    | High     |
| Loss of major retail clients                     | 15    | High     |
| AI vendor data misuse                            | 12    | High     |
| Weak security monitoring and oversight           | 12    | High     |

### **Business Continuity and Recovery Targets**

| Performance Metric         | Current State                    | Recommended Target |
| -------------------------- | -------------------------------- | ------------------ |
| Recovery Time              | 19 hours                         | 2 hours            |
| Recovery Point             | 26 hours                         | 15 minutes         |
| Platform Availability      | 97.4%                            | 99.5% or higher    |
| Administrator MFA          | Not enforced                     | 100%               |
| Security Alert Escalation  | Over 3 hours                     | 15 minutes or less |
| Notification Decision      | Over 51 hours without a decision | Within 24 hours    |
| Former Employee Accounts   | Several active                   | Zero active        |
| Vendor Risk Classification | None                             | 100%               |
| Immutable Backups          | None evidenced                   | All Tier 1 systems |

### **Recommended 30-Day Remediation Roadmap**

**Days 1–7: Immediate Risk Reduction**

- Enforce MFA on administrator and remote access accounts.
- Disable accounts belonging to former employees.
- Rotate privileged, service, and API credentials.
- Establish immutable and isolated backups.
- Appoint regulatory notification decision owners.
- Engage independent forensic investigators.
- Establish 24/7 security alert escalation.

**Days 8–14: Governance and Control Improvement**

- Conduct Business Impact Analysis workshops.
- Approve recovery objectives.
- Complete the AI vendor DPIA.
- Establish a centralized vendor inventory.
- Implement vendor risk classification.
- Adopt an updated incident response plan.
- Review cloud security configurations.
- Document regulatory notification determinations.

**Days 15–30: Validation and Executive Reporting**

- Conduct ransomware tabletop exercises.
- Perform disaster recovery and backup restoration tests.
- Issue contractual amendment requests to critical suppliers.
- Verify corrective action closure.
- Prepare an audit evidence package.
- Present the KPI and KRI dashboard to executive leadership.
- Deliver the remediation plan and supporting evidence to the major retail client.

### **Project Deliverables**

- Organizational Context and Problem Statement
- Cybersecurity Risk Assessment
- Incident Response and Business Continuity Plan
- Ransomware Incident Response Runbook
- Business Impact Analysis
- Data Protection Impact Assessment
- Cloud Security Assessment
- Third-Party Risk Management Assessment
- Audit Evidence Log
- Corrective Action Plan
- Executive Risk Report
- KPI and KRI Dashboard
- 30-Day Remediation Roadmap

### **Key Competencies Demonstrated**

- Cybersecurity Governance, Risk, and Compliance
- Enterprise Risk Management
- IT Audit and Assurance
- Security Control Assessment
- Regulatory Compliance
- Third-Party Risk Management
- Cloud Security Governance
- Business Continuity and Disaster Recovery
- Incident Response Management
- Data Privacy and Protection
- Security Risk Quantification
- Executive Reporting
- Stakeholder Management
- Risk Remediation Planning

### **Conclusion**

This project demonstrates how a structured GRC approach can help organizations respond to cybersecurity incidents, identify control weaknesses, manage regulatory obligations, strengthen operational resilience, and establish effective security governance.

By applying **NIST CSF 2.0, ISO/IEC 27001:2022, and ISO 22301:2019**, the assessment provides a practical roadmap for reducing cybersecurity risk, strengthening internal controls, improving business continuity, and restoring stakeholder confidence.

The findings are based on the supplied business case study. Recommended controls and remediation targets have not been independently implemented or validated in a live production environment.

## **Author**

**Biodun Esther Peter**

GRC Analyst | Cybersecurity Governance, Risk & Compliance | Third-Party Risk Management | IT Audit & Assurance | Information Security Compliance

- **Location:** Toronto, Ontario, Canada
- **LinkedIn:** [Insert LinkedIn profile URL]
- **Email:** [Insert professional email address]
- **Project Date:** October 12, 2026

**Professional Interests:** Cybersecurity governance, regulatory compliance, enterprise risk management, information security auditing, third-party risk management, data privacy, and organizational resilience.
