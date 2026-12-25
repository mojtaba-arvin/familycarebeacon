# Product Scope

## Product domain

FamilyCareBeacon focuses on organizing family health information and coordinating appointments, medications, tests, preventive-care tasks, and service follow-up across family members with explicit authorization.

## Capability areas under consideration

These are capability categories, not claims of implemented functionality:

- **Family health organization:** organize records and documents by the person they concern, subject to access rights.
- **Appointment coordination:** track appointments, preparation tasks, and follow-up reminders.
- **Medication information:** display or organize medication details from an identified source without recommending initiation, discontinuation, or dosage changes.
- **Test and record organization:** keep test documents and provider records accessible to authorized users while preserving their source context.
- **Preventive-care tasks:** help users track reminders and administrative follow-up based on information they choose to record or receive from a provider.
- **Service navigation:** organize contact and follow-up with healthcare services.
- **Delegated family access:** support explicit, revocable sharing among authorized family members or caregivers.

## Boundaries and exclusions

The current concept does not establish ownership of:

- Clinical diagnosis, treatment selection, prescribing, medication adjustment, or interpretation of test results.
- Emergency response, medical triage, or risk scoring.
- A provider's authoritative electronic health record or a shared patient database across unrelated people.
- Automatic access to a family member's records merely because of a family relationship.
- A specific health-data integration, interoperability standard, identity provider, storage system, or notification provider.
- A particular architecture, implementation, deployment, distribution, or release model.

## Clinical decision boundary

Healthcare professionals retain responsibility for diagnosis, treatment, medication decisions, and interpretation of clinical findings. The product concept may organize information and reminders, but it must not present them as clinical recommendations or emergency guidance. Users should be directed to their healthcare provider for clinical questions and to local emergency services for emergencies.

## Privacy, consent, and delegated access

Health information is sensitive. Any future implementation requires clear purpose limitation, valid authorization, consent and delegation management, revocation, role-appropriate access, data minimization, auditability, secure handling, and jurisdiction-specific legal review. A family member or caregiver must not receive access solely based on a claimed relationship.

## Evidence and validation boundary

The product should distinguish provider-sourced records, user-entered information, reminders, and unverified notes. Validation must include consent and access scenarios, correction and deletion workflows, and interoperability limitations. No regulatory compliance or clinical benefit is claimed here.

This document records product scope only. It does not select architecture, implementation, integrations, storage, deployment, or release decisions.
