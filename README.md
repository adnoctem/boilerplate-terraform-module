# PROVIDER MODULE Terraform module

Terraform module to manage MODULE resources. Replace this introduction with the module's purpose,
its supported use cases, and the behavior it adds to the underlying provider.

## Usage

Replace this block with a small, complete configuration for the implemented module. Include every
required input and any variable or resource declarations needed by the snippet. Use a configuration
that differs from `examples/basic`; omit ellipses and undefined references.

```hcl
module "example" {
  source = "ORG/MODULE/PROVIDER"
}
```

## Examples

Add runnable `examples/basic` and `examples/full` configurations and link them here. The full example
must show every input and nested field. Explain mutually exclusive alternatives and prerequisites;
use separate calls or documented substitutions when settings cannot be enabled together.

## Configuration

Document module-specific defaults, relationships, outputs, and lifecycle behavior here. Describe use
cases and constraints rather than guides for unrelated applications. Include provider setup only when
a non-obvious provider or unusual connection settings are essential, as with S3-compatible endpoints.
Ordinary provider configuration does not need a README tutorial.

## Initialize this template

Replace these placeholders before publishing:

| Placeholder | Meaning |
| ----------- | ------- |
| `ORG` | GitHub organization and Terraform Registry namespace; adjust separately if they differ. |
| `PROVIDER` | Provider slug in repository names and Registry module addresses. |
| `<Provider>` | Human-readable provider name in the organization name. |
| `MODULE` | Module name in the repository, Registry address, and README. |
| `OWNER` | GitHub user or `ORG/TEAM` in `.github/CODEOWNERS`. |
| `OWNER_NAME`, `OWNER_EMAIL` | Maintainer details in `.github/AUTHORS`. |

Add root `main.tf`, `variables.tf`, `outputs.tf`, and `versions.tf`. Declare engine and provider
requirements in `versions.tf`; provider configurations and credentials belong to the consuming root.
Keep provider blocks in example `versions.tf` files, separate from module usage in `main.tf`.
Use plain Markdown headings and links without badges, images, HTML headers, or generated HTML anchors.

Put optional child modules in `modules/`, native tests in `tests/*.tftest.hcl`, and shared test setup in
`tests/setup/main.tf`. The Testing workflow discovers tracked Terraform directories; add new files to
Git before running discovery commands locally. There are no resource implementations or test cases in
this template. Add behavioral tests before enabling releases.

The starting CI matrix covers Terraform 1.7.5/1.16.6 and OpenTofu 1.8.8/1.13.1. Adjust requirements and
the matrix for the chosen provider. Keep native tests credential-free, using mock cloud providers;
run live acceptance separately.

Generate README reference tables with the existing terraform-docs configuration. It includes
Requirements, Providers, Resources, Inputs, and Outputs, and disables HTML anchors. Generate provider
coverage with `formr schema . -o docs/SCHEMA.md` and check it with `formr check . --report docs/SCHEMA.md`.
Describe ownership and omissions in the [architecture guide](docs/ARCHITECTURE.md). Link it next to the generated
schema report once the report exists. This template ships without `SCHEMA.md`.
Remove this initialization section from the finished module.

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## Contributing

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for local checks and contribution guidelines, and
[UPGRADING.md](docs/UPGRADING.md) for compatibility and acceptance checks.

## Authors

Maintained by [Terraform \<Provider\> Modules](https://github.com/ORG).
See [AUTHORS](.github/AUTHORS) and [CODEOWNERS](.github/CODEOWNERS).

## License

MIT. See [LICENSE](LICENSE).
