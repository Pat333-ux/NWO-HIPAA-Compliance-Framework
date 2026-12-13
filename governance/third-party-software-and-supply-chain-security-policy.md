
# Third-Party Software and Supply Chain Security Policy

## Document Control

| Field | Details |
|---|---|
| Policy ID | NWO-HIPAA-GOV-035 |
| Policy Name | Third-Party Software and Supply Chain Security Policy |
| Version | 1.0 |
| Status | Draft — Pending Formal Approval |
| Policy Owner | Security Officer |
| Supporting Owner | Privacy Officer |
| Approving Authority | Authorized Organizational Leadership |
| Review Frequency | At least annually and upon material changes |
| Applies To | Vendors, contractors, software providers, cloud providers, developers, and applicable subcontractors |

---

## 1. Purpose

This policy establishes requirements for managing security, privacy, operational, and supply-chain risks introduced by third-party technology providers.

The organization shall implement controls designed to:

- Evaluate third-party software before adoption.
- Identify providers that may handle PHI or ePHI.
- Determine whether a business associate agreement is required.
- Reduce software supply-chain vulnerabilities.
- Protect organizational credentials and information.
- Monitor vendor security performance.
- Control third-party access.
- Manage software updates and dependencies.
- Establish incident notification expectations.
- Securely terminate third-party relationships.

## 2. Scope

This policy applies to third-party products and services used by the organization, including:

- Cloud hosting providers.
- Database providers.
- Software-as-a-Service platforms.
- Application programming interfaces.
- Identity and authentication providers.
- Software libraries and packages.
- Open-source dependencies.
- Source-code hosting platforms.
- Continuous integration and deployment services.
- Monitoring and logging services.
- Backup providers.
- Managed service providers.
- Artificial intelligence services.
- External developers and contractors.
- Blockchain infrastructure and smart-contract dependencies.

This policy applies to third parties that access organizational systems or information, as well as software components incorporated into organizational products.

## 3. Regulatory and Security References

The organization shall evaluate applicable requirements, including:

- HIPAA Security Rule, 45 CFR Part 164, Subpart C.
- 45 CFR § 164.308(a)(1), security management process.
- 45 CFR § 164.308(a)(3), workforce security.
- 45 CFR § 164.308(a)(4), information access management.
- 45 CFR § 164.308(b), business associate contracts and other arrangements.
- 45 CFR § 164.314(a), organizational requirements.
- 45 CFR § 164.504(e), business associate contracts or other arrangements.
- Applicable state and federal privacy and security requirements.
- Applicable contractual security requirements.
- Recognized software supply-chain security guidance.

Regulatory applicability shall be determined according to the organization's actual legal role and activities.

## 4. Definitions

**Third-party provider:** An external organization or individual supplying software, services, infrastructure, support, or technology components.

**Business associate:** A person or organization meeting the definition under HIPAA based on its activities and relationship with a covered entity or another business associate.

**Subcontractor:** A third party engaged by a business associate to perform functions or services involving protected health information, where applicable HIPAA requirements apply.

**Software supply chain:** The people, processes, systems, services, libraries, tools, and components used to develop, distribute, and operate software.

**Software bill of materials (SBOM):** A structured inventory of software components and dependencies.

**Vendor risk assessment:** A documented evaluation of a provider's security, privacy, operational, and contractual risks.

## 5. Third-Party Inventory

The organization shall maintain an inventory of material third-party providers and software dependencies.

The inventory shall include, where applicable:

- Provider or project name.
- Product or service description.
- Business owner.
- Technical owner.
- Information accessed or processed.
- Data classification.
- System integrations.
- Access privileges.
- Business associate status assessment.
- Contract reference.
- Security assessment status.
- Known dependencies.
- Review date.
- Relationship status.

The inventory shall be reviewed periodically and when material changes occur.

## 6. Vendor Classification

Third parties shall be classified according to risk.

### 6.1 Critical Risk

A provider may be classified as critical when its compromise or failure could:

- Expose substantial quantities of sensitive information.
- Affect systems processing ePHI.
- Disrupt essential healthcare-related operations.
- Compromise identity or privileged access.
- Affect production infrastructure.
- Interrupt critical security or recovery functions.

### 6.2 High Risk

A provider may be classified as high risk when it:

- Has privileged access to organizational systems.
- Processes sensitive organizational information.
- Supports important production services.
- Provides security, identity, or infrastructure functions.

### 6.3 Moderate Risk

A provider may be classified as moderate risk when it:

- Supports noncritical business operations.
- Processes limited organizational information.
- Has restricted system access.

### 6.4 Low Risk

A provider may be classified as low risk when it:

- Does not access sensitive information.
- Has no privileged access.
- Provides limited functionality with minimal operational impact.

Classification shall be documented and reviewed when the provider's services or access change.

## 7. Pre-Engagement Due Diligence

Before adopting a material third-party service, the organization shall conduct a risk-based assessment.

The assessment may include:

- Provider identity and business legitimacy.
- Security policies and procedures.
- Privacy practices.
- Access-control capabilities.
- Encryption practices.
- Vulnerability management.
- Incident response procedures.
- Business continuity and disaster recovery.
- Subcontractor management.
- Data storage and processing locations.
- Independent assurance reports where available.
- Security incident history where relevant and lawfully obtainable.
- Contractual protections.
- Service availability and support commitments.

The organization shall document material risks and approval decisions.

## 8. HIPAA Business Associate Assessment

Before a third party receives access to PHI, the organization shall determine whether the relationship creates a business associate or subcontractor arrangement under applicable HIPAA requirements.

The assessment shall consider:

- The parties' legal roles.
- The services performed.
- Whether PHI is created, received, maintained, or transmitted.
- Whether an applicable exception exists.
- Whether a business associate agreement is required.
- Whether downstream subcontractor obligations apply.

When required, an appropriate business associate agreement shall be executed before the provider performs covered functions involving PHI.

The agreement shall address applicable safeguards, permitted uses and disclosures, incident reporting, subcontractor obligations, and termination-related responsibilities.

A vendor's general security certification does not replace a required business associate agreement.

## 9. Contractual Security Requirements

Contracts with material third-party providers shall address applicable requirements, including:

- Authorized service scope.
- Permitted data processing.
- Confidentiality obligations.
- Access-control requirements.
- Security safeguards.
- Encryption commitments where appropriate.
- Incident notification.
- Vulnerability disclosure.
- Subcontractor management.
- Data ownership.
- Data return and deletion.
- Retention obligations.
- Audit or assurance rights where appropriate.
- Business continuity.
- Service termination.
- Regulatory cooperation.

Contract terms shall reflect the actual service and risk.

## 10. Third-Party Access Management

Third-party access shall be limited to authorized purposes.

Controls shall include:

1. Named accounts where practical.
2. Least-privilege permissions.
3. Approved authentication methods.
4. Time-limited access where appropriate.
5. Privileged access restrictions.
6. Access logging.
7. Periodic access reviews.
8. Prompt removal of unnecessary access.
9. Credential revocation at termination.
10. Restrictions on unauthorized data downloads.

Shared accounts shall be avoided where individual accountability is necessary.

Third-party access to production ePHI shall require appropriate authorization and safeguards.

## 11. Software Supply Chain Security

Software components shall be evaluated before incorporation into production systems.

The organization shall consider:

- Source authenticity.
- Maintainer reputation and project activity.
- Known vulnerabilities.
- Dependency relationships.
- Package integrity.
- Version support.
- Licensing obligations.
- Update practices.
- Malicious package risks.
- Build and distribution security.

Approved package sources shall be used where practical.

Dependencies shall not be incorporated solely because they are available or popular.

## 12. Dependency Management

Material dependencies shall be tracked through an approved inventory or software bill of materials where appropriate.

The organization shall:

- Identify direct and transitive dependencies.
- Monitor vulnerability disclosures.
- Evaluate unsupported packages.
- Apply security updates based on risk.
- Remove unnecessary dependencies.
- Verify package integrity where supported.
- Document accepted dependency risks.
- Test updates before production deployment.

Dependency updates shall follow approved change-management procedures.

## 13. Source-Code and Build-Service Security

Third-party development and build services shall be evaluated for risks involving source code, credentials, and deployment authority.

Controls shall include:

- Restricted repository permissions.
- Protected deployment credentials.
- Secure secret storage.
- Approved build runners.
- Controlled workflow permissions.
- Review of external code contributions.
- Protection of release artifacts.
- Monitoring of privileged repository actions.
- Revocation of access when no longer required.

Automated workflows shall receive only the permissions necessary to complete their assigned tasks.

## 14. Cloud and Hosted Service Security

Cloud and hosted service providers shall be evaluated according to the information and workloads they support.

The organization shall determine:

- Shared-responsibility boundaries.
- Identity and access responsibilities.
- Data encryption responsibilities.
- Logging and monitoring capabilities.
- Backup and recovery responsibilities.
- Incident notification procedures.
- Data location and processing arrangements.
- Configuration ownership.
- Subcontractor involvement.

The organization shall not assume that a provider's general compliance statement automatically establishes the organization's own compliance.

## 15. Artificial Intelligence and External Data Services

Third-party artificial intelligence services and external data-processing tools shall undergo privacy and security review before receiving organizational information.

The review shall consider:

- Whether PHI or ePHI is submitted.
- Provider data-use and retention terms.
- Training and secondary-use practices.
- Access restrictions.
- Encryption.
- Data residency.
- Logging.
- Subprocessors.
- Contractual protections.
- Applicable business associate requirements.

PHI shall not be submitted to an external service unless the processing is authorized and the required safeguards and agreements are in place.

## 16. Third-Party Monitoring

Material providers shall be monitored according to their assigned risk.

Monitoring may include:

- Periodic security reassessments.
- Review of assurance reports.
- Vulnerability notifications.
- Service availability reviews.
- Incident reports.
- Contract compliance.
- Subcontractor changes.
- Access reviews.
- Material architecture changes.
- End-of-support notifications.

Critical and high-risk providers shall receive more frequent review than low-risk providers.

Material changes shall trigger reassessment.

## 17. Security Incident Notification

Third-party contracts shall establish appropriate procedures for reporting security incidents.

The organization shall require providers to notify designated contacts promptly in accordance with applicable law and contractual requirements.

Upon notification, the organization shall:

1. Record the report.
2. Identify affected systems and information.
3. Determine whether PHI or ePHI may be involved.
4. Activate incident response procedures.
5. Preserve relevant evidence.
6. Evaluate contractual and regulatory obligations.
7. Coordinate containment and remediation.
8. Document final disposition.

The organization shall independently assess its applicable HIPAA obligations rather than relying exclusively on a vendor's determination.

## 18. Third-Party Continuity and Recovery

Critical providers shall be evaluated for their ability to support continuity of essential services.

Assessment areas may include:

- Backup arrangements.
- Recovery capabilities.
- Availability commitments.
- Redundancy.
- Disaster recovery.
- Data export capability.
- Service dependencies.
- Alternative providers.
- Termination assistance.

Recovery expectations shall be proportionate to the provider's operational importance.

## 19. BEAST System 3.0 Integration

BEAST System 3.0 shall support third-party governance through documented and testable controls.

### 19.1 Provider Registry

Where implemented, a BEAST provider registry may track:

- Provider identifier.
- Service category.
- Risk classification.
- Data-access classification.
- Contract status.
- Business associate assessment.
- Review status.
- Approval history.
- Relationship status.

The registry shall not expose PHI or confidential provider information through public interfaces.

### 19.2 Dependency Governance

BEAST software repositories should maintain dependency inventories and security review evidence.

Automated checks may include:

- Dependency vulnerability scanning.
- License validation.
- Secret scanning.
- Build integrity verification.
- Approved package-source enforcement.
- Version and release tracking.

### 19.3 Approval Controls

Third-party integrations shall require approval from responsible technical, privacy, security, and business owners as appropriate to the risk.

Automated governance systems may prevent deployment when required approval or evidence is missing.

### 19.4 LUCR and Blockchain Separation

Public blockchain infrastructure shall not be treated as a repository for PHI or confidential vendor records.

LUCR-related services shall be reviewed for:

- External dependency risks.
- Wallet and key security.
- Administrative access.
- Contract permissions.
- Public metadata exposure.
- Third-party infrastructure dependencies.

No healthcare information shall be placed on public-chain transactions.

## 20. Vendor Termination

When a third-party relationship ends, the organization shall coordinate secure termination.

The process shall include:

- Revocation of accounts and credentials.
- Removal of API access.
- Revocation or rotation of relevant keys.
- Recovery of organizational assets.
- Return of information where required.
- Secure deletion where authorized.
- Preservation of records subject to retention requirements.
- Confirmation of applicable data-disposal obligations.
- Closure of outstanding security findings.
- Update of the provider inventory.

Termination shall not result in destruction of information subject to a legal hold or other preservation requirement.

## 21. Exceptions

Exceptions shall require:

- Written justification.
- Risk assessment.
- Privacy review where applicable.
- Compensating controls.
- Authorized approval.
- Expiration or review date.
- Remediation plan where necessary.

Exceptions shall not override applicable legal or contractual obligations.

## 22. Required Evidence

The organization shall maintain appropriate evidence, including:

- Third-party inventory.
- Vendor risk assessments.
- Business associate determinations.
- Executed agreements.
- Security assurance reports.
- Dependency inventories.
- SBOMs where applicable.
- Access approval records.
- Access review records.
- Incident notifications.
- Vendor remediation plans.
- Monitoring reports.
- Termination records.
- Exception approvals.

Evidence shall be retained according to the approved retention schedule and applicable requirements.

## 23. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Executive Leadership | Approves material third-party risk decisions |
| Security Officer | Oversees technical security assessments |
| Privacy Officer | Evaluates privacy and HIPAA implications |
| Legal Counsel | Reviews applicable agreements and obligations |
| Procurement | Coordinates provider selection and contracting |
| System Owners | Identify integrations and operational dependencies |
| Engineering | Evaluates software and technical supply-chain risks |
| Internal Audit | Reviews control effectiveness |
| Workforce Members | Use only approved third-party services |

## 24. Enforcement

Violations may result in:

- Suspension of third-party access.
- Removal of unapproved software.
- Contractual remedies.
- Corrective action.
- Mandatory retraining.
- Termination of a provider relationship.
- Workforce disciplinary action.
- Referral to appropriate authorities where required.

## 25. Policy Review

This policy shall be reviewed at least annually and when material changes occur in:

- Applicable regulations.
- Third-party relationships.
- Software supply-chain risks.
- Cloud infrastructure.
- BEAST System 3.0 architecture.
- Business associate arrangements.
- Contractual obligations.
- Security incidents.

## 26. Approval Record

| Approval Role | Name | Signature | Date |
|---|---|---|---|
| Executive Authority | Pending | Pending | Pending |
| Security Officer | Pending | Pending | Pending |
| Privacy Officer | Pending | Pending | Pending |
| Legal/Compliance Reviewer | Pending | Pending | Pending |
| Engineering Lead | Pending | Pending | Pending |

---

**Implementation Notice:** This policy is a governance template. It must be validated against actual provider relationships, contracts, data flows, organizational legal status, and applicable state and federal requirements before formal adoption. A vendor's security certification or written assurance does not independently establish HIPAA compliance.
