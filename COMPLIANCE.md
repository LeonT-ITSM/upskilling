# Compliance

## Purpose and scope

This document explains how the **Battlespace Trusted Landing Zone (TLZ)** — the multi-account AWS
estate defined by this repository and deployed by [Landing Zone Accelerator on AWS
(LZA)](https://github.com/awslabs/landing-zone-accelerator-on-aws) — assures compliance with general
cloud security good practice and how that technical posture maps onto UK Ministry of Defence security
policy. It is a **control-mapping reference**, not an accreditation artefact: it shows which controls
are implemented, where they are defined in this repository, and which external standard each one
satisfies. It does not replace formal accreditation (Risk Management and Accreditation Document Set /
RMADS), a Security Case, or sign-off by the Accrediting Authority and Senior Information Risk Owner
(SIRO).

Everything referenced below is enforced as code in this repository and reconciled continuously by the
LZA pipeline. This repository defines the approved compliance baseline for the Battlespace TLZ.
Continuous assurance is supported through automated deployment, configuration monitoring, logging,
and detective controls. Overall compliance also depends on operational processes, workload
implementation, runtime monitoring, and formal assurance activities outside the scope of this repository.
### Shared responsibility model
The Battlespace TLZ provides a secure and governed AWS platform baseline. Responsibility for maintaining compliance is shared across multiple parties:
| Responsibility | Owner |
| :--- | :--- |
| Physical security of AWS facilities | AWS |
| Landing Zone controls and platform governance | Battlespace TLZ |
| AWS account management and guardrails | Battlespace TLZ |
| Application security and configuration | Workload owners |
| Data classification and handling decisions | Information Owners |
| Security accreditation and risk ownership | Accrediting Authority / SIRO |
| Security operations and monitoring | Defence SOC and platform operations teams |
This document describes technical controls implemented by the TLZ and should not be interpreted as evidence that workload-specific controls, operational procedures, or accreditation activities have been completed.

## How the TLZ assures compliance: a layered model

The TLZ's compliance posture is built in three layers, each traceable to specific files in this
repository:

1. **AWS Landing Zone Accelerator "Universal Configuration" baseline** — [`global-config.yaml`](../global-config.yaml)
   declares `# LZA Universal Configuration v1.1.0 is based on LZA v1.14.1`. This is AWS's own
   opinionated, secure-by-default reference configuration for multi-account environments, built on
   top of AWS Control Tower. Adopting it means the estate starts from AWS's baseline interpretation of
   the **AWS Foundational Security Best Practices**, **CIS AWS Foundations Benchmark**, and
   **NIST SP 800-53 Rev. 5** control sets, rather than a bespoke or partial implementation.
2. **LZA guardrail layer** — Service Control Policies, Resource Control Policies, declarative
   policies, AWS Config rules, and Control Tower controls, all deployment-target-scoped by
   organizational unit, that convert the baseline's intent into preventive and detective controls
   enforced natively by AWS (not by a process someone might skip).
3. **Battlespace / MOD-specific hardening** — additions on top of the baseline that reflect the
   defence context: the SOC log-forwarding pipeline to MoD Cloud, defence-network-aware firewall rules
   (`SITN`, `RAIDER`, `ANDURIL`), break-glass access controls, per-partner account isolation for ISV
   workloads, and a gated CI/CD pipeline requiring configuration validation before any change reaches
   the estate.

Because layers 2 and 3 are declarative configuration reconciled by LZA on every pipeline run, drift
from the approved baseline is corrected automatically rather than accumulating as an audit exception.

## Compliance framework summary

| Framework | How it's addressed | Evidence in this repository |
| :--- | :--- | :--- |
| AWS Foundational Security Best Practices (FSBP) v1.0.0 | Enabled as a Security Hub standard, organization-wide | [`security-config.yaml:64-70`](../security-config.yaml) |
| NIST SP 800-53 Rev. 5 | Enabled as a Security Hub standard; 15+ supplementary AWS Config rules added specifically for conformance-pack coverage gaps | [`security-config.yaml:71-77`](../security-config.yaml), [`security-config.yaml:310-391`](../security-config.yaml) |
| CIS AWS Foundations Benchmark v3.0.0 | Enabled as a Security Hub standard, organization-wide (v1.2.0 retained disabled for reference) | [`security-config.yaml:78-91`](../security-config.yaml) |
| AWS Well-Architected (Security Pillar) hub-and-spoke network pattern | Centralized inspection VPC, Transit Gateway-enforced routing, centralized VPC endpoints | [`network-config.yaml`](../network-config.yaml), [README § Networking](../README.md#networking) |
| NCSC Cloud Security Principles | Data at rest/in transit encryption, identity federation, separation between consumers (per-tenant accounts), secure development, audit logging — see [control domain mapping](#control-domain-mapping) below | Multiple, mapped per-domain below |
| UK Government Security Policy Framework (SPF) / GovS 007 outcomes | Risk-owned, continuously reconciled technical controls supporting the wider organizational security management system | This repository (technical control layer only — see [Out of scope](#out-of-scope-of-this-repository)) |
| JSP 440 — Defence Manual of Security | Technical controls supporting information security outcomes (access control, audit, incident detection) that JSP 440 requires be in place for MOD information systems | See [UK MOD standards mapping](#uk-mod-standards-mapping) |
| JSP 453 — Digital Policies and Standards for Defence | Technical controls supporting secure communications, cryptographic key protection, CIS assurance evidence, network segregation, boundary protection and operation of digital services in Defence | See [UK MOD standards mapping](#uk-mod-standards-mapping) |

### Information classification and handling
The Battlespace TLZ provides technical controls suitable for hosting MOD information systems and supports handling requirements through encryption, audit logging, network segregation, access control, and centralized monitoring.
The TLZ does not determine the classification of information stored within workloads. Protective marking, handling caveats, retention requirements, and data ownership responsibilities remain with the relevant Information Owner and system sponsoring authority.
Workload teams remain responsible for ensuring that their use of the platform is appropriate for the information being processed.

## Control domain mapping

### 1. Organizational guardrails (preventive controls)

New accounts land under `Root` behind a **quarantine SCP**
([`service-control-policies/lza-quarantine.json`](../service-control-policies/lza-quarantine.json))
until the Accelerator has successfully run against them — an unmanaged account can never take action
beyond what LZA itself requires. From there, layered SCPs
([`service-control-policies/`](../service-control-policies/)) restrict tampering with CloudTrail,
Config, and security-service configuration; block root-account use; and enforce encryption and
networking guardrails, scoped independently per organizational unit
([`organization-config.yaml:46-121`](../organization-config.yaml)). A companion **Resource Control
Policy** ([`rcp-policies/lza-core-rcp-guardrails-1.json`](../rcp-policies/lza-core-rcp-guardrails-1.json))
enforces a data perimeter: it denies non-TLS ("insecure transport") API calls, denies unauthorized
external modification of S3/SQS/KMS/Secrets Manager resources, and still permits read access, on every
principal in the organization regardless of the identity policy attached to them.

- **General practice:** this is the AWS Organizations preventive-guardrail pattern recommended by the
  AWS Security Reference Architecture — deny-by-default at the organization boundary, independent of
  any single account's IAM configuration.
- **JSP 440 / JSP 453-related security objectives:** boundary and access controls that cannot be bypassed by a
  misconfigured or compromised account — directly supporting the "protect" and "boundary protection"
  outcomes both JSPs require of a Defence information system.

### 2. Identity and access management

[`iam-config.yaml`](../iam-config.yaml) centralizes federated access through **AWS IAM Identity
Center**, delegated to the `SharedServices` account, with least-privilege permission sets
(`ReadOnly`, `PowerUser`, `FullAdministratorAccess`) assigned per organizational unit or, for the ISV
partner accounts (`DigitalBarriersDev`, `AronditeDev`, `SentryViewSystemsDev`, `Sherpa6Dev`, `ATRS1`),
per individual account group — giving each partner integration its own isolated blast radius. Session
duration is capped at 120 minutes for every permission set. A single, tightly boundaried break-glass
path exists in the `Management` account (`breakGlassUser01`, constrained by
[`iam-policies/breakglass-user-boundary-policy.json`](../iam-policies/breakglass-user-boundary-policy.json)),
and every successful break-glass login triggers a dedicated `SecurityHigh` CloudWatch alarm
([`security-config.yaml:205-215`](../security-config.yaml)). Password policy enforces a 14-character
minimum, full complexity, 24-generation reuse prevention, and a 90-day maximum age
([`security-config.yaml:110-119`](../security-config.yaml)). IAM Access Analyzer runs
organization-wide ([`security-config.yaml:107-108`](../security-config.yaml)).

- **General practice:** federated SSO over long-lived IAM users, least privilege, per-tenant
  isolation for third-party workloads, and monitored emergency access — core tenets of AWS's identity
  guidance and the CIS AWS Foundations Benchmark IAM control family.
- **JSP 440 intent:** personnel/account accountability, least privilege, and monitored privileged
  access — the technical enforcement of JSP 440's access-control and audit requirements.

### 3. Network security and segmentation

[`network-config.yaml`](../network-config.yaml) implements a hub-and-spoke topology: a single
Transit Gateway in the `Network` account routes all spoke-to-spoke and spoke-to-internet traffic
through a centralized **AWS Network Firewall** inspection VPC before it can leave or enter a workload
VPC (README § Networking). Firewall rules are Suricata-format
([`firewall-rules/rules.txt`](../firewall-rules/rules.txt)) and explicitly scoped to named,
defence-network-aware IP sets — the home Region CIDR, centralized VPC endpoint ranges, and the
on-premises/defence network pools reachable over the Transit Gateway (`SITN A/B/C`, `RAIDER`,
`ANDURIL`) — rather than broad allow rules. **VPC Block Public Access** is enforced declaratively
across the Security and Production OUs
([`declarative-policies/lza-core-vpc-block-public-access.json`](../declarative-policies/lza-core-vpc-block-public-access.json)),
with narrow, explicit per-account exemptions rather than an opt-out default. IP addressing is centrally
managed through Amazon VPC IPAM from a single `10.0.0.0/8` pool, removing the possibility of
overlapping or ad-hoc CIDR allocation across accounts.

- **General practice:** default-deny network segmentation with mandatory centralized inspection —
  the AWS Security Reference Architecture's recommended pattern for regulated, multi-tenant estates,
  and directly aligned to NCSC's "boundary firewalls and internet gateways" and network segregation
  principles.
- **JSP 453-related security objectives:** CIS boundary protection and network segregation between accreditation
  boundaries — the Transit Gateway/Network Firewall enforcement point is the technical evidence a CIS
  accreditation would expect for "all cross-boundary traffic is inspected."

### 4. Data protection and encryption

Default EBS volume encryption with customer-managed KMS keys is enforced organization-wide
([`security-config.yaml:10-13`](../security-config.yaml)), as is the S3 Public Access Block
([`security-config.yaml:14-17`](../security-config.yaml)). AWS Config rules extend encryption
verification to services the Security Hub standards don't cover directly — DynamoDB, Secrets Manager,
SageMaker, CodeBuild artifacts, CloudWatch Log Groups, and AWS Backup recovery points
([`security-config.yaml:298-391`](../security-config.yaml), [`security-config.yaml:474-483`](../security-config.yaml)).
The Resource Control Policy denies any API call made without TLS (`aws:SecureTransport: false`) across
S3, SQS, KMS, Secrets Manager, and STS, and separately denies unauthorized disabling, deletion, or
re-keying of KMS keys tagged as Accelerator-managed
([`rcp-policies/lza-core-rcp-guardrails-1.json`](../rcp-policies/lza-core-rcp-guardrails-1.json)).

- **General practice:** encryption at rest and in transit enforced at the organization level (not
  per-resource opt-in), matching NCSC's "protecting data in transit" and "protecting data at rest"
  cloud security principles and the CIS/FSBP encryption control families.
- **JSP 453-related security objectives:** cryptographic protection of information in transit and at rest, and controlled
  management of key material — the KMS guardrails are the closest technical analogue this cloud estate
  has to JSP 453's ComSec/key-management expectations, though physical cryptographic key custody
  (where applicable) sits outside AWS entirely and outside this repository's scope.

### 5. Logging, monitoring, and audit

Logging is centralized in the `LogArchive` account ([`global-config.yaml:227-298`](../global-config.yaml)).
AWS Control Tower manages the organization-wide CloudTrail trail directly (LZA's own CloudTrail
configuration is deliberately disabled to avoid duplication —
[`global-config.yaml:230-245`](../global-config.yaml)); CloudWatch Logs are dynamically partitioned to
S3 with 365-day retention and lifecycle transition to Glacier Instant Retrieval
([`dynamic-partitioning/log-filters.json`](../dynamic-partitioning/log-filters.json)); and Session
Manager activity is streamed to CloudWatch Logs from every account carrying the `EC2-Default-SSM-Role`.
Five purpose-built CloudWatch metric filters and alarms in the `Management` account detect the specific
events a Defence SOC cares about — CloudTrail tampering, KMS key disabling/deletion, S3 bucket policy
changes, root account usage, and break-glass logins — routed to severity-tiered SNS topics
(`SecurityHigh`/`SecurityMedium`/`SecurityLow`) ([`security-config.yaml:121-230`](../security-config.yaml)).
**Amazon GuardDuty** is enabled organization-wide with S3, EKS, EC2, RDS, and Lambda protection,
exporting findings to S3 every six hours; **AWS Security Hub** aggregates findings multi-Region under
the Audit account as delegated administrator
([`security-config.yaml:29-91`](../security-config.yaml)). On top of the AWS-native tooling, a
dedicated SOC ingestion pipeline (`*-LogArchive-SOC-Integration`, `*-Audit-SOC-Log-Transformation` —
[`cloudformation/README.md`](../cloudformation/README.md)) transforms and forwards security-relevant
logs to the **MoD Cloud Elastic Filebeat** service, giving the Defence SOC an out-of-band, real-time
feed independent of anyone querying the AWS estate directly.

- **General practice:** immutable, centralized, tamper-alarmed audit logging with a dedicated
  security-event pipeline — the FSBP/CIS logging control family and NCSC's "audit information for
  users" principle, implemented so that log configuration changes are themselves alarmed events.
- **JSP 440 / JSP 453-related security objectives:** continuous monitoring and audit trail requirements, and onward
  reporting of security-relevant events to a MOD-operated SOC — the Filebeat forwarding pipeline is the
  concrete mechanism by which this estate's audit data reaches Defence's own security monitoring
  function rather than remaining solely within AWS.

#### 5a. Vulnerability management
The TLZ supports vulnerability and exposure management through continuous monitoring and automated security assessment capabilities.
Controls include:
- AWS Security Hub aggregation and alerting
- Amazon GuardDuty threat detection
- AWS Config compliance monitoring
- Infrastructure-as-Code validation during pull requests
- Software Composition Analysis (SCA) in CI/CD pipelines
- Infrastructure security scanning using Viperlight
Responsibility for remediation of application vulnerabilities, operating system vulnerabilities, container image security issues, and workload-specific software defects remains with the owning delivery team.
The TLZ provides visibility and governance mechanisms; remediation ownership remains with the appropriate workload owner.
#### 5b. Security incident management
Security events are identified through multiple sources including:
- AWS Security Hub
- Amazon GuardDuty
- AWS Config
- CloudWatch alarms
- CloudTrail audit events
Security-relevant logs and findings are forwarded through the Battlespace SOC integration pipeline to MOD security monitoring services. Detection, triage, investigation, and escalation activities are performed in accordance with Battlespace and Defence Digital operational security processes.
The TLZ supports incident detection and reporting but does not replace wider organizational incident management procedures.
### 6. Configuration compliance and auto-remediation

**AWS Config** runs a curated rule set — organization-wide baseline rules plus Management-account-only
rules Control Tower cannot deploy itself — covering IAM hygiene, encryption-at-rest, network exposure,
and backup coverage ([`security-config.yaml:232-511`](../security-config.yaml)). Two of these rules
carry **automatic remediation**: an EC2 instance missing its SSM instance profile is corrected via an
SSM Automation document within 60 seconds (up to five attempts —
[`security-config.yaml:392-412`](../security-config.yaml)), and a load balancer found without access
logging enabled has logging attached automatically to the centralized ELB log bucket
([`security-config.yaml:413-435`](../security-config.yaml)). AWS Control Tower additionally enforces
nine detective controls at the organizational-unit level covering CloudTrail data events, log group
encryption, IAM group membership, inline policy prohibition, unauthorized internet gateways, unrestricted
IGW routes, SageMaker key configuration, Security Hub enablement, and backup plan minimums
([`global-config.yaml:48-192`](../global-config.yaml)).

- **General practice:** continuous configuration compliance with remediation-as-code, so drift is a
  self-healing event rather than a finding that waits for the next audit cycle — the pattern AWS Config
  and Security Hub's "Auto Remediation" reference architecture is built for.
- **JSP 440 intent:** the "maintain" and "continuous assurance" expectation that a system's security
  configuration is verified and corrected on an ongoing basis, not just at accreditation.

### 7. Backup and resilience

An AWS Organizations backup policy defines Continuous (35-day, point-in-time recovery), Hourly,
Daily, Weekly (all 365-day retention), and Monthly (730-day retention) plans, with Windows VSS enabled
on every plan ([`backup-policies/primary-backup-plan.json`](../backup-policies/primary-backup-plan.json)),
enforced organization-wide by a companion tag policy
([`organization-config.yaml:123-172`](../organization-config.yaml)) so a resource is only ever
protected by intentionally tagging it, never by manual, account-by-account backup configuration.

- **General practice:** organization-level backup policy with a documented recovery point/retention
  regime, matching AWS Backup's recommended enterprise pattern and supporting business-continuity
  requirements independent of any single account administrator.
- **JSP 440 intent:** availability and resilience of information assets — a required outcome under
  JSP 440's protection of Defence information, evidenced here as an enforced, non-optional policy.

Backup protection does not by itself demonstrate recoverability. Recovery procedures should be validated through operational testing and disaster recovery exercises conducted by workload owners and service management teams.
### 8. Supply chain integrity and change management

Every pull request to this repository must pass Markdown/YAML/JSON linting and spell-check
([`lint.yml`](../.github/workflows/lint.yml)), and a full LZA `validate-config` and CDK `synth` against
the actual `awslabs/landing-zone-accelerator-on-aws` engine using short-lived OIDC-federated AWS
credentials ([`validate.yml`](../.github/workflows/validate.yml)) — meaning a change that would fail to
deploy, or that the LZA engine itself rejects, cannot merge. Every push and pull request additionally
runs software composition analysis, **SLSA provenance** generation, and an infrastructure-as-code
security scan via Viperlight ([`sca.yml`](../.github/workflows/sca.yml),
[`.viperlightrc`](../.viperlightrc), configured to fail the build on any medium-or-higher finding). All
changes are owned and reviewed by `@defencedigital/battlespace-engineering`
([`.github/CODEOWNERS`](../.github/CODEOWNERS)); merges to `main` are the sole deployment trigger, and
`sync.yml` force-mirrors the validated configuration to AWS CodeCommit, from which the LZA pipeline
applies it.

- **General practice:** a gated CI/CD pipeline with mandatory review, automated security scanning, and
  build provenance — the Secure Software Development Framework (SSDF) / SLSA supply-chain integrity
  pattern applied to infrastructure-as-code rather than application code.
- **JSP 440 / JSP 453-related security objectives:** formal, auditable change control over a Defence information system's
  configuration, with no path for an unreviewed or unvalidated change to reach production — the
  evidence trail an accreditation change-control process would require.

## UK MOD standards mapping

| MOD policy area (as commonly scoped) | Technical control in this repository | File(s) |
| :--- | :--- | :--- |
| JSP 440 — access control & accountability | Federated SSO, least-privilege permission sets, per-tenant account isolation, monitored break-glass | [`iam-config.yaml`](../iam-config.yaml) |
| JSP 440 — audit & continuous assurance | Organization CloudTrail, centralized log retention, tamper alarms, AWS Config auto-remediation | [`security-config.yaml`](../security-config.yaml), [`global-config.yaml`](../global-config.yaml) |
| JSP 440 — availability & resilience | Organization-wide, tag-driven backup policy across five retention tiers | [`backup-policies/primary-backup-plan.json`](../backup-policies/primary-backup-plan.json) |
| JSP 440 — change control | Mandatory PR review, config validation against the live LZA engine, protected `main` | [`.github/workflows/`](../.github/workflows/), [`.github/CODEOWNERS`](../.github/CODEOWNERS) |
| JSP 453 — boundary protection & network segregation | Transit Gateway-enforced, firewall-inspected hub-and-spoke topology; defence-network-aware Suricata rules | [`network-config.yaml`](../network-config.yaml), [`firewall-rules/rules.txt`](../firewall-rules/rules.txt) |
| JSP 453 — cryptographic key protection | Organization-wide KMS enforcement, guarded key lifecycle via RCP, TLS-only data perimeter | [`rcp-policies/lza-core-rcp-guardrails-1.json`](../rcp-policies/lza-core-rcp-guardrails-1.json), [`security-config.yaml`](../security-config.yaml) |
| JSP 453 — security incident reporting to Defence SOC | SOC ingestion/transformation pipeline forwarding to MoD Cloud Elastic Filebeat | [`cloudformation/README.md`](../cloudformation/README.md) |

## Accepted design deviations
The Battlespace TLZ is based on the AWS Landing Zone Accelerator Universal Configuration. Where operational requirements require deviations from the published baseline, those deviations are documented and approved through Battlespace governance processes.
Examples include:
- Defence-specific firewall rule sets
- Dedicated workload account patterns
- Per-partner account isolation arrangements
- Additional SOC log collection and forwarding integrations
- Defence network integration requirements
Deviations from the AWS reference architecture are reviewed as part of assurance and governance activities and are not applied without change control approval.
## Compliance evidence
Evidence supporting the operation of controls described in this document may be obtained from:
- AWS Config compliance records
- AWS Security Hub findings
- Amazon GuardDuty findings
- AWS CloudTrail audit logs
- AWS Control Tower dashboards
- CloudWatch Logs and metric alarms
- GitHub pull request history
- GitHub Actions validation workflows
- Infrastructure-as-Code repositories
- AWS Organizations policy configuration
These artefacts provide evidence of control implementation, operation, and ongoing monitoring for assurance and accreditation activities.
## Out of scope of this repository

This repository provisions and continuously reconciles **technical** controls only. It does not, and
cannot, evidence:

- Physical security of the underlying AWS data centres (covered by AWS's own accreditations — see AWS
  Artifact — rather than by MOD directly).
- Personnel security, vetting, and clearance management for individuals granted access.
- Formal system accreditation, the Risk Management and Accreditation Document Set (RMADS), or sign-off
  by the Accrediting Authority/SIRO.
- Penetration testing, IT Health Check (ITHC), or red-team assurance activity — the
  `aws-security-agent-pentest` VPC (README § Networking) provides a dedicated environment for this
  activity but does not itself constitute evidence that it has occurred.
- Organizational/procedural security management (incident response playbooks, security awareness
  training, supplier assurance) required by the wider HMG Security Policy Framework.

These sit with the Battlespace programme's wider security management system and should be referenced
alongside this document, not inferred from it.

## Keeping this document current

This mapping is only accurate for the configuration checked into this repository at a point in time.
Whenever a control referenced above is added, removed, or materially changed — a new Security Hub
standard, a new SCP/RCP, a change to the backup or logging retention regime — update the relevant
section of this document in the same pull request, per the repository's [Contributing](../README.md#contributing)
process.
## Compliance statement limitation
This document describes the technical controls implemented by the Battlespace TLZ and maps those controls to recognised security frameworks and MOD policy objectives.
It should not be interpreted as a guarantee of compliance with any specific framework, standard, or accreditation regime. Formal compliance and accreditation determinations remain the responsibility of the relevant risk owners, accrediting authorities, and governance bodies.

