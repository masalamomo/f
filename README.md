# Cloud Computing Lab Practicals

This folder contains practical work for an Enterprise Cloud Strategy course.

## Files in this folder

- [`practicalfile.pdf`](practicalfile.pdf) - lab manual and source for the aims and questions below.
- [`Cloud_Lab_Outputs_Only.pdf`](Cloud_Lab_Outputs_Only.pdf) - compiled outputs for all 10 practicals.
- Practical working files are present for:

| Practical | Files |
| --- | --- |
| 3 - Cloud TCO and ROI Analysis | [`P3/Lab3_Cloud_TCO_and_ROI_Analysis.xlsx`](P3/Lab3_Cloud_TCO_and_ROI_Analysis.xlsx) |
| 5 - Highly Available Hybrid Cloud Architecture | [`P5/Lab5_HA_Hybrid_Cloud_Architecture.drawio.xml`](P5/Lab5_HA_Hybrid_Cloud_Architecture.drawio.xml), [`P5/Lab5_HA_Hybrid_Cloud_Tables.xlsx`](P5/Lab5_HA_Hybrid_Cloud_Tables.xlsx) |
| 7 - 6R Migration Strategy | [`P7/Lab7_6R_Migration_Strategy.xlsx`](P7/Lab7_6R_Migration_Strategy.xlsx) |
| 8 - Cloud Governance and IAM | [`P8/Lab8_Cloud_Governance_IAM.drawio.xml`](P8/Lab8_Cloud_Governance_IAM.drawio.xml), [`P8/Lab8_Cloud_Governance_IAM.xlsx`](P8/Lab8_Cloud_Governance_IAM.xlsx) |

## Practical aims and questions

### Practical 1 - Enterprise Cloud Adoption Strategy

**Question:** Develop an Enterprise Cloud Adoption Strategy using Cloud First / Cloud Smart.

**Aim:** To evaluate an enterprise application portfolio and decide which workloads should move to cloud, remain on-premises, or use a hybrid architecture.

**Viva questions:**
- What is Cloud First?
- Why is Cloud Smart different from blindly moving everything to cloud?
- What factors can justify retaining a workload on-premises?
- Why should migration be performed in waves?

### Practical 2 - Cloud Center of Excellence (CCoE)

**Question:** Design a Cloud Center of Excellence (CCoE) and Stakeholder Responsibility Model.

**Aim:** To design an organizational structure that governs cloud adoption while enabling application teams to use cloud safely and consistently.

**Viva questions:**
- What is the purpose of a CCoE?
- What is the difference between R and A in RACI?
- Why should FinOps be represented in a CCoE?
- How does a CCoE avoid becoming only an approval committee?

### Practical 3 - Cloud TCO and ROI Analysis

**Question:** Perform Cloud TCO and ROI Analysis for an Enterprise Workload.

**Aim:** To calculate and compare three-year on-premises and cloud costs and determine an example ROI using an explicitly stated formula.

**Viva questions:**
- What is TCO?
- Why include migration cost?
- Why must the ROI formula be stated?
- What happens to ROI if migration cost increases?

### Practical 4 - FinOps Cost Analysis and Optimization

**Question:** Perform Cloud Cost Analysis and Optimization using FinOps Principles.

**Aim:** To analyze monthly cloud spend, identify optimization opportunities and calculate the resulting saving.

**Viva questions:**
- What is FinOps?
- What is rightsizing?
- Why are tags important?
- What is the difference between cost reduction and cost optimization?

### Practical 5 - Highly Available Hybrid Cloud Architecture

**Question:** Design a Highly Available Hybrid Cloud Architecture with SLA Requirements.

**Aim:** To design a hybrid architecture that keeps services available during common component failures and documents an SLA target.

**Viva questions:**
- What is an SLA?
- What is a single point of failure?
- Why use multiple availability zones?
- What is the role of health checks?

### Practical 6 - Disaster Recovery and RPO/RTO

**Question:** Design a Disaster Recovery Architecture and Calculate RPO/RTO.

**Aim:** To design a DR solution and verify its recovery time against a business target.

**Viva questions:**
- RPO vs RTO?
- Why does backup frequency affect RPO?
- Can RTO be zero?
- Why should DR be tested rather than only documented?

### Practical 7 - 6R Migration Strategy

**Question:** Assess a Legacy Application and Select the Appropriate 6R Migration Strategy.

**Aim:** To assess workloads and map each to Retain, Retire, Rehost, Relocate, Repurchase or Refactor.

**Viva questions:**
- Name the six Rs.
- When would Retire be appropriate?
- Rehost vs Refactor?
- Why might an organization Retain a workload?

### Practical 8 - Cloud Governance and IAM

**Question:** Perform Cloud Governance and IAM Implementation for an Enterprise.

**Aim:** To create a role-based cloud access model with governance guardrails, least privilege, MFA and auditability.

**Viva questions:**
- Authentication vs authorization?
- What is least privilege?
- Why should applications use workload identities?
- Why is MFA especially important for privileged users?

### Practical 9 - Zero Trust Security Model

**Question:** Implement a Zero Trust Security Model for a Cloud Application.

**Aim:** To design application access so that identity and policy are verified instead of assuming that network location automatically implies trust.

**Viva questions:**
- What is Zero Trust?
- Why is a VPN alone not Zero Trust?
- What is least privilege?
- Why are logs important in Zero Trust?

### Practical 10 - DevSecOps Pipeline

**Question:** Implement a Basic DevSecOps Pipeline with Cloud-Native Security Checks.

**Aim:** To create a CI workflow that automatically tests application code, checks dependencies, builds a container and scans it before deployment.

**Viva questions:**
- What is DevSecOps?
- Why run security checks before deployment?
- What does npm audit check?
- What does exit-code: '1' accomplish in the scanner step?
- Why should the Docker image be scanned?
