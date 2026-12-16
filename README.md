# Azure DevOps to AWS with Workload Federation

![An authorized pipeline receives temporary role credentials from AWS STS before running a Terraform plan](overview.svg)

[Editable diagram](overview.drawio)

## Business problem

A deployment pipeline needs a way to identify itself to AWS without a team storing and rotating an AWS access key. Operators also need to distinguish an identity failure from a policy finding or a tooling failure before changing permissions.

## What was built

A manually triggered Azure DevOps proof pipeline used an OIDC-only service connection and an AWS sandbox role. The proof role had no resource permission policy. Two independently triggered pipelines tested selected policies with Checkov. A third pipeline used the federated role to produce a plan with three proposed changes. The scans and the plan were separate runs.

## Tools used and what they do

| Tool | Purpose |
| --- | --- |
| Azure Pipelines and AWS Toolkit | Authorize a specific pipeline to request a token for its service connection. |
| OpenID Connect (OIDC) and AWS STS | Verify the issuer, audience and service-connection subject and issue temporary role credentials. |
| Checkov | Evaluate selected Bicep and Terraform policies, including deliberately failing examples. |
| Terraform | Validate configuration and show proposed changes in a plan. |

## Build your own

1. **Define the test boundary.** Use an Azure DevOps test project, a dedicated service connection and a sandbox AWS account. Authorize only the intended proof pipeline to use the connection and leave AWS access-key fields empty.
2. **Establish the trust relationship.** Confirm the issuer, expected audience and exact service-connection subject against your own configuration. Configure the sandbox OIDC provider and scope the role trust to those values, keeping the complete token private.
3. **Prove identity first.** Run `aws sts get-caller-identity` in the federated pipeline task and compare the account and assumed role to the intended values. Stop on a mismatch before running Terraform.
4. **Exercise the policy checks.** Create two versions of a Bicep storage template that differ only in `supportsHttpsTrafficOnly` and two versions of an S3 versioning configuration, one suspended and one enabled. Run the targeted Checkov rules `CKV_AZURE_3` and `CKV_AWS_21` on their respective pairs. Confirm the selected rule fails on each deliberate defect and passes after the correction.
5. **Generate a reviewable plan.** Validate the configuration locally. In the federated job, initialize with `-backend=false -lockfile=readonly` and create a saved plan with `-refresh=false`. Inspect the action counts and resource types and end the test at plan review.

## Proof it worked

| Test | Recorded outcome |
| --- | --- |
| Trust boundary | Before AWS trust existed, the proof pipeline failed to assume the role. After trust was configured, it assumed the expected role without stored AWS keys. |
| Targeted policy gates | The Bicep HTTPS-only check and Terraform S3 versioning check each failed on the intended fixture and passed on its corrected counterpart. |
| Plan | After fixing the runner checksum issue, the pipeline proposed an S3 bucket, a public-access block and versioning configuration. The plan showed three creates, zero updates and zero deletes. The job checked the three resource addresses and their create actions in the saved plan. This test exercised neither live drift detection nor authorization to apply changes. |

## Troubleshooting, scaling and production use

One run successfully authenticated and then failed because the provider lock lacked the Linux runner checksum. Regenerating the lock with verified checksums for the runner and workstation platforms fixed the plan without broadening the role. A branch or pipeline change should prompt a review of who can use the service connection or edit its authorized pipeline. For production, separate planning and applying permissions and review the plan against the intended account before approving changes.

## Closeout

Pipeline authorization was revoked and the exercise role and dedicated AWS OIDC provider were removed. The Azure DevOps source and run history were retained. Before removing a provider in a shared account, check whether any other roles trust it.
