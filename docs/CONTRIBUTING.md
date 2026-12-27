# Terraform &lt;Provider&gt; Modules - `terraform-PROVIDER-MODULE` Repository Contributing Guidelines

## Repository layout

The root defines the public interface and implementation. Put optional child modules in `modules/`,
runnable configurations in `examples/`, and native tests in `tests/`. Maintainer guidance lives in `docs/`
and CI, ownership and tool configuration live in `.github/`.

## Development checks

Install Terraform, OpenTofu, Bun, pre-commit, terraform-docs, and TFLint, then run
`pre-commit install` and `pre-commit run --all-files`. Stage any hook edits and repeat until two consecutive runs pass.
The hooks format Terraform, regenerate root and submodule documentation, validate configurations,
and check workflows, spelling, Markdown, and secrets. Shared configuration lives in `.github/linters/`.

The starting CI matrix covers Terraform 1.7.5/1.16.6 and OpenTofu 1.8.8/1.13.1.
Adjust the starting matrix to match the chosen providers and confirm they support the selected engines.
CI discovers directories from tracked files. Stage new files before checking discovery.

Run `terraform init -backend=false`, `terraform validate` and `terraform test` from the root.
Repeat with `tofu` in place of `terraform`.
Initialize and validate each example, child module and test helper separately.
Use `tests/*.tftest.hcl` for native test cases and `tests/setup/main.tf` for shared setup.
Follow the [Terraform testing tutorial][testing_tutorial].
Mock cloud providers so tests need no credentials or live infrastructure.
You can use real local providers to check rendering and transformations.
Assert observable behavior and compatibility guarantees instead of repeating implementation details.

### Generated documentation

Generate `docs/SCHEMA.md` once the module is implemented. The template ships without a report.
For later checks, use the engine and provider versions recorded in the report.
Run these commands from the repository root after initialization.

```sh
terraform-docs -c .github/linters/.terraform-docs.yml .
formr schema . -o docs/SCHEMA.md
formr check . --report docs/SCHEMA.md
```

Formr's default policy checks for a complete inventory and unresolved analysis. Strict interface checks and
exception annotations are still unavailable. Review mappings and defaults yourself. A passing check cannot
tell you whether an omission is intentional. Document ownership and omissions in [ARCHITECTURE.md](ARCHITECTURE.md).

Review all provider settings, resource and data source fields, nested blocks, computed attributes and outputs.
Expose supported configurable properties and explain fixed values and lifecycle limits. Keep provider
credentials in the calling root.

## Live acceptance

Before a production release, create the resources in a disposable account or project.
Confirm a second plan shows no changes, test updates and then remove the resources.
Mocks cannot verify live API behavior, quotas or capacity.

## Documentation style

Use a plain Markdown title, a short purpose statement, Usage, Examples, and module-specific
configuration/lifecycle notes, followed by generated reference tables and Contributing, Authors,
and License. Avoid images, badges, HTML headers, and generated HTML anchors in READMEs.

Usage must be a small, complete module configuration that differs from the basic example. Declare
required inputs and referenced resources; do not use ellipses or undefined references. Avoid routine
provider setup tutorials. Explain provider configuration only when a non-obvious provider or unusual
connection settings are essential. Keep provider blocks in example `versions.tf` files.

Describe use cases instead of recipes for unrelated applications. The full example must show every
input and nested field, with alternatives and prerequisites explained. Use separate configurations
where settings are mutually exclusive or installation stages require separate plans. Keep examples
runnable; do not combine incompatible settings just to list them.

## Continuous integration and releases

Testing and Super-Linter run independently on pushes and pull requests targeting `main` or `next`.
Both also support manual dispatch. Testing runs the full pre-commit gate and TFLint before the engine matrix.
After its own checks pass on a push, it dispatches the standalone Release workflow with the tested SHA.
Super-Linter does not gate that dispatch. Release rejects a tested SHA if the branch has advanced.

All workflows default to zero token permissions; jobs receive only the permissions they need.
Actions are pinned to commit SHAs. Renovate configuration is in `.github/renovate.json`.
Releases use the repository's `GITHUB_TOKEN`; no personal access token is required.
Manual Release runs may omit the SHA to release the selected branch head; use a tested SHA when possible.

Semantic Release uses `.releaserc` and conventional commits to publish release notes, tags,
and the changelog. Configure repository rules to allow its authorized release writes.
Until the first version exists, a successful push publishes nothing. Replace the placeholders and
add meaningful module tests before running Release manually on `main` with `bootstrap` to publish
`0.1.0`. Afterward, the selected branch must contain a version tag. During 0.x, fixes release a patch
and features and breaking changes release a minor version. Mark incompatible changes with a `BREAKING CHANGE:`
footer. From v1 onward, remove the 0.x release rule and release incompatible changes in a new major version.

Include compatibility tests for behavior that callers rely on.
Document changes to engine and provider requirements, inputs, defaults, outputs, map keys and resource
addresses in the [upgrade guide][upgrading]. Include deprecations, provider behavior changes and migration examples.
Explain replacements and provide `moved` blocks or explicit
migration steps when addresses change. Keep resource names and keys stable where possible.

## ℹ️ Commit Message Format

Commits follow [Conventional Commits][conventional_commits], with one addition: the body opens with objective bullet points. Every line wraps at 72
columns.

```text
<type>(<scope>): <summary>

- <objective change>
- <objective change>

<one objective paragraph: why the change was needed>

Fixes #<issue>
BREAKING CHANGE: <what breaks and how to migrate>
```

### Header

The type is lowercase, the summary imperative and lowercase, with no trailing period.

| Type       | Use                                  |
| ---------- | ------------------------------------ |
| `feat`     | A new feature                        |
| `fix`      | A bug fix                            |
| `docs`     | Documentation only                   |
| `refactor` | A change that neither fixes nor adds |
| `test`     | Tests only                           |
| `build`    | The build system or dependencies     |
| `ci`       | The CI configuration                 |
| `chore`    | Anything else that does not release  |

The type decides the release: `feat` releases a minor version and `fix` a patch, and while the project is 0.x a breaking change releases a minor version.
Split mixed work into separate commits.

### Scopes

| Scope                  | Covers                                                 |
| ---------------------- | ------------------------------------------------------ |
| `modules`, `module/*`  | Root module, shared interfaces or a named child module |
| `example`, `example/*` | Examples or one named example                          |
| `tests`, `tests/*`     | Test suite or one subject                              |
| `actions`              | Workflows, hooks and dependency updates                |
| `docs`                 | Repository documentation                               |

### Body

Required for every type except `docs`. The bullets state what changed; the closing paragraph states why. Neither narrates how the change was found.

### Footer

Footers hold only `Fixes #<issue>` and `Closes #<issue>` references and `BREAKING CHANGE: <what breaks and how to migrate>`.

### Reverts

Use `revert:` followed by the original header. Include the reverted commit's SHA and explain the reason in the body.

<!-- INTERNAL REFERENCES -->

<!-- File references -->

[upgrading]: UPGRADING.md

<!-- Third-party -->

[testing_tutorial]: https://developer.hashicorp.com/terraform/tutorials/configuration-language/test
[conventional_commits]: https://www.conventionalcommits.org/en/v1.0.0/
