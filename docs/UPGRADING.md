# Upgrading `terraform-PROVIDER-MODULE`

State the Terraform, OpenTofu and provider version requirements of the current release in one sentence.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the documented inputs. Terraform can silently discard
unknown properties when converting a value to an object.

Add any checks specific to this module. If no release has required changes, say so here and omit the example sections below.

## From v1 to v2

Replace this example with the actual versions from the tags and changelog. Put the newest transition first.
Include a minor or patch release only when callers need to change or check something.

| Before               | After                        |
| -------------------- | ---------------------------- |
| Old value or address | Replacement value or address |

Explain what callers must change, which differences to expect in the plan and which changes should stop the upgrade.
Say when the steps have not been tested on live resources.

## Taking over existing resources

Keep this section only if the module has specific import instructions. Give the resource addresses, import IDs,
order of operations and expected plan. Say whether anyone has tested the steps on live resources.
