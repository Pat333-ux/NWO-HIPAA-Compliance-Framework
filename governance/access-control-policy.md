
# Identity and Access Control Policy

**Document ID:** NWO-HIPAA-GOV-021  
**Policy Version:** 1.0  
**Policy Owner:** Security Officer  
**Approval Authority:** Authorized Executive Governance  
**Review Frequency:** At least annually and following material regulatory, organizational, or system changes  
**Classification:** Internal — Security Governance

---

## 1. Purpose

This policy establishes requirements for identifying users, authenticating identities, authorizing access, monitoring account activity, and removing access when it is no longer required.

The objectives are to:

- Prevent unauthorized access to PHI and ePHI.
- Establish unique user identification.
- Apply least-privilege access.
- Enforce role-based authorization.
- Protect privileged accounts.
- Establish account provisioning and termination procedures.
- Support emergency access.
- Maintain access-control evidence.
- Monitor and periodically review permissions.
- Protect service accounts and system integrations.

## 2. Scope

This policy applies to:

- Workforce members.
- Administrators.
- Developers.
- Compliance personnel.
- Security personnel.
- Contractors.
- Vendors and business associates, where applicable.
- Application accounts.
- Service accounts.
- API identities.
- Automated processes.
- Systems that create, receive, maintain, or transmit PHI.
- Systems that can affect the security of systems containing PHI.

Access to non-PHI systems must also be controlled when those systems can influence protected environments.

## 3. Regulatory Foundation

This policy supports applicable requirements under:

- HIPAA Security Rule, 45 CFR 164.308(a)(3), Workforce Security.
- HIPAA Security Rule, 45 CFR 164.308(a)(4), Information Access Management.
- HIPAA Security Rule, 45 CFR 164.312(a), Access Control.
- HIPAA Security Rule, 45 CFR 164.312(d), Person or Entity Authentication.
- HIPAA Security Rule, 45 CFR 164.308(a)(5), Security Awareness and Training.
- HIPAA Security Rule, 45 CFR 164.308(a)(1), Security Management Process.
- Applicable state and federal security requirements.

The organization shall distinguish required implementation specifications from addressable implementation specifications and document the required analysis and decisions.

## 4. Definitions

**Authentication:** Verification that a user or system is the identity it claims to be.

**Authorization:** Determination of what an authenticated identity is permitted to access or perform.

**Least Privilege:** Limiting access to the minimum permissions necessary for assigned responsibilities.

**Role-Based Access Control (RBAC):** Assigning permissions through approved organizational roles.

**Privileged Account:** An account with elevated administrative or security permissions.

**Service Account:** A non-human identity used by an application, integration, or automated process.

**Emergency Access:** Controlled access needed to support emergency circumstances.

**PHI:** Protected health information as defined by HIPAA.

**ePHI:** PHI created, received, maintained, or transmitted electronically.

## 5. Governance and Responsibilities

### 5.1 Executive Governance

Executive governance shall:

- Approve the access-control framework.
- Support separation of duties.
- Review significant access-control risks.
- Ensure appropriate resources are available.

### 5.2 Security Officer

The Security Officer shall:

- Maintain access-control standards.
- Review security risks involving identity and access.
- Oversee privileged access safeguards.
- Coordinate access-control assessments.
- Review significant access violations.

### 5.3 Compliance Officer

The Compliance Officer shall:

- Evaluate applicable HIPAA access requirements.
- Review access-control policy compliance.
- Coordinate audit evidence.
- Escalate material privacy concerns.

### 5.4 Managers and Supervisors

Managers shall:

- Request access based on legitimate job responsibilities.
- Confirm role assignments.
- Report workforce changes.
- Review access when duties change.
- Request timely access removal.

### 5.5 System Administrators

System administrators shall:

- Provision approved accounts.
- Enforce technical access controls.
- Protect privileged credentials.
- Maintain access logs.
- Disable accounts when authorized.
- Document administrative changes.

### 5.6 Workforce Members

Workforce members shall:

- Use only assigned accounts.
- Protect authentication credentials.
- Avoid sharing accounts.
- Access only authorized information.
- Report suspected account compromise.
- Follow approved access procedures.

## 6. Unique User Identification

Each workforce member accessing systems containing ePHI must be assigned a unique user identity, consistent with applicable requirements.

The organization shall:

- Prevent routine sharing of individual accounts.
- Associate activity with the responsible identity.
- Maintain account ownership records.
- Disable inactive or unauthorized accounts.
- Document approved exceptions.

Shared technical accounts, where necessary, must have compensating accountability controls and restricted access.

## 7. Identity Verification and Authentication

Authentication controls shall be appropriate to system risk and the sensitivity of information.

Controls may include:

- Password-based authentication.
- Multi-factor authentication.
- Hardware security keys.
- Certificate-based authentication.
- Approved single sign-on.
- Device-based authentication.
- Mutual TLS for system integrations.

Authentication mechanisms must be protected against unauthorized use, credential theft, replay, and brute-force attacks.

## 8. Password and Credential Management

The organization shall maintain credential standards addressing:

- Secure password creation.
- Prohibition of credential sharing.
- Secure credential storage.
- Protection against credential disclosure.
- Account recovery.
- Compromised credential response.
- Secure reset procedures.
- Restrictions on default credentials.

Passwords must not be stored in plaintext.

Systems should use approved password hashing and authentication mechanisms appropriate to the application and current security standards.

Secrets, API keys, certificates, and tokens must be stored in approved secret-management systems rather than source code or public repositories.

## 9. Multi-Factor Authentication

Multi-factor authentication shall be implemented according to applicable legal requirements, organizational policy, and documented risk assessments.

MFA should be prioritized for:

- Privileged accounts.
- Remote access.
- Administrative interfaces.
- Cloud management platforms.
- Systems containing sensitive PHI.
- High-risk integrations.

The organization shall document its MFA requirements, approved methods, and exception process.

## 10. Role-Based Access Control

Permissions should be assigned through approved roles.

Example roles include:

| Role | General access purpose |
|---|---|
| Privacy Officer | Privacy administration and authorized compliance review |
| Security Officer | Security administration and oversight |
| Compliance Auditor | Read-only access to approved audit evidence |
| System Administrator | Approved technical administration |
| Developer | Authorized development and testing environments |
| Healthcare Workforce | Access necessary for assigned healthcare duties |
| Vendor Support | Limited, approved support access |
| Executive Reviewer | Approved governance and oversight information |

Actual permissions must be documented in an access-control matrix.

Role names alone do not authorize access to PHI.

## 11. Least-Privilege Principle

Access must be limited to the minimum permissions necessary for assigned duties.

The organization shall:

- Avoid unnecessary administrative privileges.
- Restrict access to sensitive records.
- Separate development and production access.
- Limit vendor permissions.
- Review excessive permissions.
- Restrict access to PHI based on approved job functions.

The minimum-necessary standard under the Privacy Rule must be applied where applicable. Access control should also support other HIPAA requirements, including treatment-related access rules and applicable exceptions.

## 12. Workforce Account Provisioning

Before granting access, the organization shall verify:

1. The workforce member's identity.
2. Current workforce status.
3. Business justification.
4. Manager approval.
5. Required training status.
6. Appropriate role assignment.
7. System owner approval where required.
8. Any additional security requirements.

Access must not be granted solely because a user requests it.

Provisioning activities must be recorded.

## 13. Workforce Transfers and Role Changes

When a workforce member changes responsibilities:

- Existing permissions must be reviewed.
- Unnecessary access must be removed.
- New permissions must be approved.
- Privileged access must be reassessed.
- Updated role assignments must be documented.

Permissions from a previous position must not automatically remain active when no longer justified.

## 14. Workforce Termination

When workforce access is no longer authorized, accounts and credentials must be disabled or modified promptly according to documented termination procedures.

The process shall address:

- User accounts.
- Remote access.
- Privileged credentials.
- API tokens.
- Device access.
- Physical access credentials.
- Active sessions.
- Vendor access.
- Shared secrets known to the departing individual.

Termination procedures must be coordinated with Human Resources, management, and system owners as applicable.

## 15. Privileged Access Management

Privileged access must be restricted to authorized personnel with documented business needs.

Controls should include:

- Separate administrative accounts where appropriate.
- MFA.
- Approval before privileged access is granted.
- Restricted administrative workstations.
- Privileged activity logging.
- Periodic privilege review.
- Secure credential storage.
- Emergency revocation procedures.
- Separation of duties.

Administrators should not use privileged accounts for routine activities that do not require elevated permissions.

## 16. Emergency Access

The organization shall maintain procedures for emergency access to systems containing ePHI.

Emergency access procedures must:

- Identify authorized emergency roles.
- Define approval or activation requirements.
- Restrict access to necessary functions.
- Record the reason for access.
- Log emergency actions.
- Require subsequent review.
- Revoke temporary permissions when no longer needed.

Emergency access must not become an ordinary method of bypassing access controls.

## 17. Automatic Logoff and Session Management

The organization shall evaluate and implement session controls appropriate to system risk.

Controls may include:

- Session expiration.
- Automatic logoff.
- Reauthentication for sensitive actions.
- Session revocation.
- Concurrent session restrictions.
- Device inactivity controls.
- Protection against session hijacking.

The Security Officer shall document the organization's selected approach and relevant risk considerations.

## 18. Application and API Access

Applications and APIs accessing PHI must enforce authentication and authorization.

Controls should include:

- Unique application identities.
- Approved service accounts.
- Scoped API permissions.
- Secure token handling.
- Credential rotation.
- Rate limiting.
- Input validation.
- Access logging.
- Secure error handling.
- Revocation procedures.

API permissions must be limited to the operations required by the integration.

## 19. Service Account Management

Service accounts must have:

- A documented owner.
- A defined business purpose.
- Approved permissions.
- Secure credential storage.
- Restricted interactive login where appropriate.
- Monitoring.
- Rotation or renewal procedures.
- A documented retirement process.

Unused service accounts must be disabled or removed through an approved process.

## 20. Vendor and Business Associate Access

Third-party access must be approved and restricted.

Before granting access, the organization shall evaluate:

- Business justification.
- Applicable contractual requirements.
- BAA status where required.
- Security risk.
- Access scope.
- Authentication requirements.
- Monitoring.
- Expiration date.

Vendor access should be time-limited where practical and reviewed periodically.

## 21. Access Reviews

Access reviews shall be performed periodically according to system risk and organizational policy.

Reviews should verify:

- User identity.
- Workforce status.
- Role assignment.
- Business justification.
- Privileged permissions.
- Vendor access.
- Service account ownership.
- Unused accounts.
- Conflicting permissions.

Review results must be documented.

High-risk and privileged access should receive more frequent review than low-risk access.

## 22. Access Logging and Monitoring

Systems containing ePHI must implement audit controls appropriate to applicable HIPAA requirements.

Monitoring should address:

- Successful authentication.
- Failed authentication.
- Account creation.
- Permission changes.
- Privileged activity.
- Access to sensitive information.
- Emergency access.
- Account disabling.
- API access.
- Suspicious access patterns.

Logs must be protected from unauthorized access and modification.

The organization shall maintain procedures for investigating suspicious activity.

## 23. Unauthorized Access Response

Suspected unauthorized access must be reported and handled under the organization's security incident response procedures.

Response activities may include:

1. Restricting or disabling affected access.
2. Preserving relevant evidence.
3. Identifying affected systems.
4. Determining the information involved.
5. Investigating the event.
6. Evaluating breach notification obligations.
7. Correcting access-control weaknesses.
8. Documenting the incident.
9. Tracking corrective actions.

A security incident must receive an appropriate assessment; access-control logs alone do not establish whether a reportable breach occurred.

## 24. BEAST System 3.0 Integration

BEAST System 3.0 may support identity and access governance through:

- Identity registries.
- Role definitions.
- Permission matrices.
- Access request workflows.
- Approval records.
- Privileged access controls.
- Session management.
- Access review schedules.
- Account lifecycle tracking.
- Security event references.
- Audit evidence.

### 24.1 Access Decision Requirements

A BEAST authorization decision should evaluate:

- Authenticated identity.
- Workforce or service status.
- Assigned role.
- Requested resource.
- Requested operation.
- Applicable permissions.
- Relevant restrictions.
- Access approval status.
- Session and authentication context.

Authorization decisions must be enforced by the actual application or infrastructure layer. A policy document or governance record alone cannot prevent unauthorized access.

### 24.2 Deterministic Access Records

Access records should maintain:

- Unique event identifier.
- User or service identity.
- Resource identifier.
- Requested action.
- Authorization result.
- Applicable policy version.
- Event timestamp.
- Approval reference where required.
- Integrity metadata.

Records must not unnecessarily expose PHI.

### 24.3 LUCR Separation

LUCR token ownership, balances, transfers, staking, or governance participation must not grant access to PHI.

Healthcare access must be based on legitimate identity, role, authorization, and applicable legal requirements.

No patient should be required to own, purchase, stake, or transfer LUCR tokens to obtain healthcare services or exercise HIPAA rights.

PHI must not be stored on a public blockchain.

## 25. Access-Control Testing

The organization shall periodically test access controls.

Testing may include:

- Unauthorized access attempts.
- Role-permission validation.
- Privileged account review.
- Terminated account testing.
- API authorization testing.
- Session expiration testing.
- Emergency access review.
- Cross-tenant isolation testing where applicable.

Testing must be authorized and performed without unnecessary exposure of PHI.

## 26. Documentation and Evidence Retention

The organization shall maintain records of:

- Access approvals.
- Account provisioning.
- Role assignments.
- Privileged access.
- Access reviews.
- Terminations.
- Emergency access.
- Access-control exceptions.
- Security incidents.
- Access-control testing.

HIPAA-required documentation shall be retained according to applicable regulatory requirements.

Under 45 CFR 164.316(b)(2)(i), documentation required by the Security Rule generally must be retained for six years from creation or the date it was last in effect, whichever is later.

Technical logs and other operational records may have different retention periods under the approved records-retention schedule.

## 27. Exceptions

Exceptions must be documented and approved by authorized governance personnel.

Each exception must include:

- Identity or role affected.
- System affected.
- Business justification.
- Access requested.
- Risk assessment.
- Compensating safeguards.
- Approval authority.
- Expiration or review date.

No exception may authorize access prohibited by applicable law or policy.

## 28. Policy Review and Approval

This policy shall be reviewed:

- At least annually.
- Following material HIPAA regulatory changes.
- Following significant security incidents.
- Following major identity or infrastructure changes.
- Following material changes to BEAST System 3.0.
- Following access-control audit findings.

All revisions must be version-controlled and approved before becoming effective.

## 29. Compliance Statement

The organization shall maintain identity and access controls appropriate to its legal role, systems, workforce responsibilities, and risk environment.

Access to PHI must be authorized, limited, monitored, and removed when no longer required.

This policy supports HIPAA compliance but does not independently establish HIPAA certification or guarantee regulatory compliance.

---

**End of Policy**
