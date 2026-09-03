# Tag Enforcement Recommendation

## Purpose

This document sets out how required-tag compliance is enforced across the
organization, who is responsible for tagging which resources, and why the
AWS-provided AWS Config managed rule is the recommended approach over the
custom alternatives that were explored.

The tags in scope are the governance tags validated by the Organizations
tagging policies and checked for presence by AWS Config (for example
`Environment`, `Organisation`, and `BackupPlan`).

## Recommendation

**Use the AWS Config managed rule `REQUIRED_TAGS` to enforce tag presence,
and accept its supported-resource-type coverage as the enforcement boundary.**

This is a detective control: it reports resources that are missing required
tags as `NON_COMPLIANT` in AWS Config, and those findings roll up through
Security Hub into the Audit (delegated admin) account for central review by
the security team. It does not block resource creation and does not send an
alert by itself.

The recommendation is to use the AWS-provided solution rather than build a
custom rule. The managed rule requires no code, no custom CloudFormation, and
no ongoing maintenance, and it is already wired into `security-config.yaml`
using the accelerator's native rule schema.

## What the managed rule covers

`REQUIRED_TAGS` evaluates a fixed, AWS-defined list of **30 resource types**.
Tag presence is enforced on these types and no others:

| Service        | Resource types                                                                                                                                                              |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ACM            | `Certificate`                                                                                                                                                               |
| Auto Scaling   | `AutoScalingGroup`                                                                                                                                                          |
| CloudFormation | `Stack`                                                                                                                                                                     |
| CodeBuild      | `Project`                                                                                                                                                                   |
| DynamoDB       | `Table`                                                                                                                                                                     |
| EC2            | `CustomerGateway`, `Instance`, `InternetGateway`, `NetworkAcl`, `NetworkInterface`, `RouteTable`, `SecurityGroup`, `Subnet`, `Volume`, `VPC`, `VPNConnection`, `VPNGateway` |
| ELB            | `LoadBalancer` (Classic), `LoadBalancer` (v2)                                                                                                                               |
| RDS            | `DBInstance`, `DBSecurityGroup`, `DBSnapshot`, `DBSubnetGroup`, `EventSubscription`                                                                                         |
| Redshift       | `Cluster`, `ClusterParameterGroup`, `ClusterSecurityGroup`, `ClusterSnapshot`, `ClusterSubnetGroup`                                                                         |
| S3             | `Bucket`                                                                                                                                                                    |

Coverage is independent of how a resource is created (console, API, CLI,
Terraform, CDK, or CloudFormation) because AWS Config evaluates the recorded
state of the resource, not the provisioning method.

## Splitting BackupPlan from the other tags

Tag presence is enforced using **two separate `REQUIRED_TAGS` rules** rather
than one. This is deliberate, because the tags do not apply to the same set of
resources.

### Rule 1 — BackupPlan tag

The `BackupPlan` tag only makes sense on resources that can actually be backed
up by AWS Backup. Its allowed values (`Continuous`, `Hourly`, `Daily`,
`Weekly`, `Monthly`) mirror the backup plans defined in
`backup-policies/primary-backup-plan.json`. Enforcing `BackupPlan` on
resources that cannot be backed up (for example an internet gateway or a route
table) would produce meaningless non-compliance.

This rule is therefore **scoped to backup-eligible resource types only**:

- `AWS::EC2::Instance`
- `AWS::EC2::Volume`
- `AWS::DynamoDB::Table`
- `AWS::S3::Bucket`

### Rule 2 — Governance tags (Environment, Organisation)

The governance tags apply to **every taggable resource**, not just
backup-eligible ones. They are therefore enforced across the **widest set of
resource types the `REQUIRED_TAGS` managed rule supports** (the full 30 listed
above), so that VPCs, subnets, load balancers, RDS/Redshift resources, and so
on are all checked for these tags.

### Why not one combined rule

A single rule would force a compromise: either scope it narrowly (and miss
governance-tag checks on most resource types), or scope it widely (and raise
false `BackupPlan` non-compliance on resources that can never be backed up).
Splitting keeps each tag on the resource types where it is meaningful.

| Rule                      | Tags enforced                 | Resource scope                                                                   |
| ------------------------- | ----------------------------- | -------------------------------------------------------------------------------- |
| `required-backupplan-tag` | `BackupPlan`                  | Backup-eligible types only (EC2 Instance, EC2 Volume, DynamoDB Table, S3 Bucket) |
| `required-standard-tags`  | `Environment`, `Organisation` | All 30 supported `REQUIRED_TAGS` types                                           |

## Ownership split

Because the managed rule evaluates several resource types that the LZA
configuration itself creates, tagging responsibility is split between the LZA
owning team and the workload owners.

### LZA team responsibility

The following in-scope resource types are **created and managed by this LZA
configuration** (primarily in `network-config.yaml`). These objects must be
tagged by the LZA owning team, by adding the required tags to the relevant
definitions in the LZA config. If they are not tagged there, the LZA-owned
network scaffold will itself show as non-compliant.

- `AWS::EC2::VPC` — all VPCs (workload VPCs, plus `endpoints`, `ingress`,
  `egress`, `inspection`, `sharedservices`) and VPCs created via
  `vpcTemplates`.
- `AWS::EC2::Subnet` — all subnets defined per VPC.
- `AWS::EC2::RouteTable` — all route tables defined per VPC.
- `AWS::EC2::InternetGateway` — internet gateways attached where
  `internetGateway: true`.
- `AWS::EC2::NetworkAcl` — custom NACLs defined in `network-config.yaml`.
- `AWS::EC2::SecurityGroup` — the baseline security groups defined in the LZA
  config (for example `Web_sg`, `App_sg`, `Data_sg`).
- `AWS::EC2::NetworkInterface` — ENIs created by LZA-managed constructs
  (NAT gateways, firewall endpoints, transit gateway attachments, VPC
  endpoints).

> Note: Transit gateways and NAT gateways are also LZA-managed, but are not in
> the `REQUIRED_TAGS` supported list, so they are not evaluated by this rule.

### Workload owner responsibility

The following in-scope resource types are **not created by the LZA
configuration**. They are provisioned by workload teams within their accounts
and must be tagged by those teams:

- `AWS::EC2::Instance`
- `AWS::EC2::Volume`
- `AWS::EC2::SecurityGroup` — any security groups created beyond the LZA
  baseline.
- `AWS::EC2::NetworkInterface` — ENIs attached to workload-created resources.
- `AWS::DynamoDB::Table`
- `AWS::S3::Bucket`
- `AWS::RDS::*` and `AWS::Redshift::*` resources
- `AWS::ElasticLoadBalancing*::LoadBalancer`
- `AWS::ACM::Certificate`, `AWS::AutoScaling::AutoScalingGroup`,
  `AWS::CloudFormation::Stack`, `AWS::CodeBuild::Project`

> Note: `AWS::EC2::CustomerGateway`, `AWS::EC2::VPNConnection`, and
> `AWS::EC2::VPNGateway` are not used in this environment (connectivity is via
> Transit Gateway), so they are in-scope for the rule but currently have no
> resources to evaluate.

## Alternatives considered (not recommended)

Two custom approaches were explored to extend enforcement to resource types
outside the managed rule's 30 (for example Lambda, KMS, SNS, SQS, EFS, FSx,
CloudWatch Log Groups, ECS, EKS). Both were rejected for this iteration.

### Option: Custom AWS Config rule using CloudFormation Guard

A custom-policy Config rule could evaluate every resource type recorded by AWS
Config, giving much broader coverage than the managed rule.

- **Higher cost.** Broadening the scope to all recorded resource types
  significantly increases the number of billable rule evaluations and
  configuration items across the estate. AWS Config bills roughly $0.001 per
  rule evaluation and $0.003 per configuration item; the Guard engine itself is
  free, so cost is driven by resource volume and change frequency, not by the
  rule. As an early estimate this is in the order of **~$75/month at ~10
  accounts**, rising to **several hundred dollars per month at ~50 accounts**.

  Note that this does not scale as a flat per-account cost. The per-account cost
  **increases over time** because:

  - **Accounts grow.** A new or empty account generates few evaluations; a
    mature workload account accumulates far more resources, and therefore more
    evaluations and configuration items.
  - **Change frequency compounds.** Every configuration change triggers a
    billable evaluation, so busier accounts cost disproportionately more.

  As a result, the ~$75/month figure for 10 accounts is a floor for a young
  estate; the total scales faster than account count alone as accounts fill up
  and churn increases.

- **Requires customization.** It is not a first-class option in the
  accelerator's rule schema. It must be deployed as a custom CloudFormation
  StackSet via `customizations-config.yaml`, and must be authored to create
  only the Config rule (the recorder and delivery channel are managed by
  Control Tower and must not be touched).
- **Ongoing maintenance.** The policy, template, and scope require ownership
  and upkeep as AWS services change.
- **Capturing tag data across object types is hard.** Different resource types
  represent tags differently in their configuration. AWS Config does normalize
  tags into a single top-level field, which helps, but reliably distinguishing
  "missing required tag" from "resource cannot be tagged" still requires
  careful policy logic and validation against real configuration items for
  each type. This is the most fragile part of the approach.

### Option: Custom AWS Config rule using Lambda

Functionally equivalent coverage to the Guard option, but implemented as a
Lambda-backed custom rule.

- Same broader-coverage benefit, and the same higher cost profile.
- First-class in the accelerator schema, but introduces **code to own** — a
  Lambda function, its execution role, and its runtime lifecycle.
- Same fundamental difficulty in **capturing tag data consistently across
  object types**, with the added burden of maintaining the function.

## Configuration changes

The following changes to the LZA configuration files implement the recommended
approach.

### Changes made

- **`tagging-policies/mandatory-tag-policy.json`** (new file) — Organizations
  tagging policy that validates the allowed **values** of the `Environment`
  (`Development`, `Staging`, `Production`) and `Organisation` (`Army`, `Navy`,
  `Air`) tags. `enforced_for` lists explicit `service:resourceType` entries
  (the wildcard `"*"` is not valid for tag policies).
- **`organization-config.yaml`** — registered the new policy under
  `taggingPolicies` as `MandatoryTagPolicy`, deployed to the `Infrastructure`
  and `Workloads` OUs (matching the existing `OrgTagPolicy` and `S3TagPolicy`).
- **`security-config.yaml`** — added the two detective `REQUIRED_TAGS` Config
  rules under `awsConfig.ruleSets` (all-account rule set):
  - `{{ AcceleratorPrefix }}-required-backupplan-tag` — `BackupPlan`, scoped to
    backup-eligible resource types.
  - `{{ AcceleratorPrefix }}-required-standard-tags` — `Environment` and
    `Organisation`, scoped to all 30 supported resource types.

> Value validation (tagging policies) and presence checking (Config rules) are
> two complementary layers: the tagging policy constrains the value when a tag
> is present, and the Config rule reports when a required tag is missing.

### Scoping enforcement by OU

Both the tagging policy and the Config rules are assigned through
`deploymentTargets.organizationalUnits`, so enforcement can be targeted at
specific OUs. As currently configured they target both `Infrastructure` and
`Workloads`, which means the LZA-managed network scaffold (in the
`Infrastructure` OU) is in scope and must be tagged in `network-config.yaml`.

If the LZA team prefers not to tag their managed resources, enforcement can
instead be scoped to the workload OUs only, excluding the LZA-team-managed OUs.
For example, target:

- `Workloads/Dev`
- `Workloads/Test`
- `Workloads/Prod`
- `Workloads/Sandbox`

and omit `Infrastructure`. This applies the `Environment` / `Organisation`
requirement to workload accounts while leaving the LZA-managed
`Infrastructure` OU (which contains the Network, Perimeter, and SharedServices
accounts) out of scope. The trade-off is that the LZA-owned network resources
would then not be checked for these tags at all.

This scoping choice applies independently to the `MandatoryTagPolicy` in
`organization-config.yaml` and to the two `REQUIRED_TAGS` rule sets in
`security-config.yaml` — they can be aligned, or the policy can be applied more
broadly than the detective rule if desired.

### Changes still required

- **`network-config.yaml`** — _required only if the `Infrastructure` OU is kept
  in scope_ (see **Scoping enforcement by OU**). Add the `Environment` and
  `Organisation` tags to the LZA-managed network resources listed under **LZA
  team responsibility** (VPCs, subnets, route tables, internet gateways, NACLs,
  and the baseline security groups). Each of these definitions supports a
  `tags:` block. Until this is done, the LZA-owned network scaffold will be
  reported as non-compliant by the `required-standard-tags` rule. If
  enforcement is scoped to the workload OUs only, this change is not needed.
- **Workload configurations** — workload teams must ensure the resources they
  create carry the required tags; this is outside the LZA configuration.

## Summary

- Enforce required tags using the AWS-provided `REQUIRED_TAGS` managed rule.
- Accept its 30 supported resource types as the enforcement boundary.
- The LZA owning team tags the network-layer objects that the LZA config
  creates; workload owners tag the resources they create.
- Compliance is reviewable centrally in the Audit account via Security Hub.
- The custom Guard and Lambda options provide broader coverage but were
  rejected for now due to cost, customization, maintenance, and the difficulty
  of reliably reading tag data across differing resource types.
