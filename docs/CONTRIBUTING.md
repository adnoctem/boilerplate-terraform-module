# Terraform &lt;Provider&gt; Modules - `terraform-PROVIDER-MODULE` Repository Contributing Guidelines

## Repository layout

The root defines the public interface and implementation. Put optional child modules in `modules/`,
runnable configurations in `examples/`, and native tests in `tests/`. Maintainer guidance lives in `docs/`
and CI, ownership and tool configuration live in `.github/`.

## Development checks

Install Terraform, OpenTofu, Bun, pre-commit, terraform-docs, and TFLint, then run
`pre-commit install` and `pre-commit run --all-files`. Stage any hook edits and repeat until two consecutive runs pass.
The hooks format Terraform, regenerate root-module documentation, validate configurations,
and check workflows, spelling, Markdown, and secrets. Shared configuration lives in `.github/linters/`.

Run `terraform init -backend=false`, `terraform validate`, and `terraform test`
(or the equivalent `tofu` commands). Initialize and validate examples, child modules, and test helpers too.
Use `tests/*.tftest.hcl` for native test cases and `tests/setup/main.tf` for shared setup.
Follow the [Terraform testing tutorial][testing_tutorial].
Mock cloud providers; keep default tests independent of cloud credentials and live infrastructure.
Assert observable behavior and compatibility guarantees instead of repeating implementation details.

Keep generated provider coverage in `docs/SCHEMA.md` once the module is implemented.
Use the Formr commands in the [upgrade guide][upgrading] to regenerate and check the report.
Document resource ownership and reasons for omissions in [ARCHITECTURE.md](ARCHITECTURE.md).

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
and features and breaking changes release a minor version.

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
