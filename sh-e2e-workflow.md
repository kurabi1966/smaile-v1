## **1.3 Stakeholders and End-to-End Business Workflows**

We will focus only on what is relevant to your CTO interview and high-level architecture.

### **A. Key stakeholders**

| Stakeholder            | Responsibility                                                        |
| ---------------------- | --------------------------------------------------------------------- |
| Patient                | Receives dental treatment and insurance benefits.                     |
| Dental clinic          | Diagnoses, treats and submits claims.                                 |
| Insurance company      | Manages policies, coverage, approvals and payments.                   |
| TPA                    | Manages insurance operations on behalf of insurers, where applicable. |
| Smaile Health          | Provides the technology platform and AI capabilities.                 |
| Regulatory authorities | Oversee healthcare, insurance and data protection compliance.         |

### **B. Core business workflows**

I would identify five major end-to-end workflows.

| Workflow                    | Process                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Provider onboarding         | Registration → Verification → Contract → Network activation                          |
| Patient onboarding          | Identification → Eligibility → Coverage verification                                 |
| Diagnosis and approval      | Examination → X-ray → AI assessment → Treatment plan → Insurance approval            |
| Claims and settlement       | Treatment → Claim submission → Validation → Approval → Payment                       |
| Risk and product management | Data collection → Risk assessment → Predictive pricing → Insurance product modelling |

### **C. Main business workflow**

The most important workflow for understanding our future architecture is the following:

**Patient visits dental clinic**

Dental clinic

**Verify eligibility and coverage**

Insurance system

**Examination and X-ray acquisition**

Dentist

**AI-powered image analysis**

Smaile Health

**Diagnosis validation and treatment plan**

Dentist

**Fraud, coverage and pricing validation**

Smaile Health

**Treatment preauthorization**

Insurer / TPA

**Treatment execution**

Dentist

**Claim submission and validation**

Clinic / Smaile Health

**Claim approval and financial settlement**

Insurer / TPA

### **D. Architectural conclusions**

From these workflows, we can identify five major architectural requirements:

- Multiple stakeholder interfaces.
- Integration with insurance and dental clinic systems.
- Workflow and business rules management.
- AI-powered clinical and insurance decision support.
- Human decision-making, traceability and auditing.
