# Local toolchain for building and testing SDLC Agents.
#   brew bundle check --file=Brewfile     # what is missing
#   brew bundle --file=Brewfile           # install what is missing
# Already on this machine (2026-12-02) and therefore not listed: gh, git, jq, docker,
# terraform, trivy, osv-scanner, awscli, kubectl, helm, node, pnpm, uv.
# CI pins exact versions; locally the latest Homebrew versions are fine.
#
# Homebrew 7 loads entries from non-official taps only after you trust them. Trust only the
# entries listed here (not whole taps), once, before running brew bundle:
#   brew trust --formula hashicorp/tap/packer
#   brew trust --cask terraform-linters/tap/tflint
# tflint is no longer in Homebrew core; its maintainers publish it as a cask in their own tap.

tap "hashicorp/tap"
tap "terraform-linters/tap"

# Contracts and manifests
brew "check-jsonschema"
brew "yq"

# Secrets and code scanning
brew "gitleaks"
brew "trufflehog"
brew "semgrep"

# Dependencies, SBOM and signing
brew "syft"
brew "grype"
brew "cosign"

# GitHub Actions security
brew "actionlint"
brew "zizmor"

# Containers and shell
brew "hadolint"
brew "shellcheck"
brew "pre-commit"

# Terraform and policy-as-code
cask "terraform-linters/tap/tflint"
brew "terraform-docs"
brew "checkov"
brew "conftest"
brew "opa"
brew "infracost"
brew "hashicorp/tap/packer"

# Cloud posture, network and hosts
brew "prowler"
brew "testssl"
brew "ansible"

# Performance testing
brew "k6"
