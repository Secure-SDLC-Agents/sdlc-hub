# sdlc-hub

Marketplace and home of **SDLC Agents**: Claude Code plugins that apply secure SDLC and AIDLC practices to any application. They cover architecture and threat modeling, application security, testing, QA, CI/CD and supply-chain security, Terraform and IaC security, cloud, network and OS hardening, release engineering, SRE, AI/LLM security, and privacy and compliance.

> **Status:** Phase 0 (foundation) is complete, and the core plugin `sdlc` 0.1.0 is released and listed in this marketplace. See the [roadmap](docs/MASTER-PLAN.md#10-roadmap).

## How it works

- **Agents** (Claude Code plugins, one repository each) design, generate, review and fix.
- **Guardrails** (`sdlc-guardrails`, reusable GitHub Actions workflows and policies) enforce the hard gates in CI, because model output is not deterministic.
- Both use the same **control IDs**, so `/sdlc:status` can show every applicable control as pass, fail, accepted risk or not applicable, with evidence.

Details: [master plan](docs/MASTER-PLAN.md) · [ADR-0001](docs/adr/0001-claude-code-plugins-and-marketplace.md)

## Using it

Once per machine:

```text
/plugin marketplace add Secure-SDLC-Agents/sdlc-hub
/plugin install sdlc@sdlc-hub
```

In an application repository, `/sdlc:init` writes the app profile and the project `.claude/settings.json`, then lists the `claude plugin install <plugin>@sdlc-hub --scope project` commands each developer runs once.

## Plugins

| Repository | Plugin | Purpose | Status |
|---|---|---|---|
| `sdlc-core` | `sdlc` | Orchestrator: init, gates, status, safety hooks, control catalog | released: [`sdlc--v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-core/releases/tag/sdlc--v0.1.0) ([spec](docs/specs/sdlc-core.md)) |
| `sdlc-architect` | `architect` | Requirements, architecture, ADRs, threat modeling | planned |
| `sdlc-appsec` | `appsec` | Secure coding, SAST/SCA/secrets, DAST | planned |
| `sdlc-testing` | `testing` | Test strategy and test cases | planned |
| `sdlc-cicd` | `cicd` | Pipelines, CI/CD security, supply chain | planned |
| `sdlc-iac` | `iac` | Terraform engineering and IaC security | planned |
| `sdlc-cloud` | `cloud` | Cloud architecture and posture (AWS first) | planned |
| `sdlc-netsec` | `netsec` | Network security | planned |
| `sdlc-hardening` | `hardening` | OS, host and container hardening | planned |
| `sdlc-qa` | `qa` | QA, E2E, performance, accessibility | planned |
| `sdlc-release` | `release` | Deployment and release engineering | planned |
| `sdlc-sre` | `sre` | SLOs, observability, incidents, DR, AIOps | planned |
| `sdlc-aisec` | `aisec` | AI/LLM security and LLMOps | planned |
| `sdlc-grc` | `grc` | Privacy and compliance | planned |

## Repository contents

| Path | Contents |
|---|---|
| `.claude-plugin/marketplace.json` | Marketplace catalog; every plugin pinned to a reviewed tag and commit |
| `docs/MASTER-PLAN.md` | Goals, architecture, agent catalog, roadmap |
| `docs/DECISIONS.md` | Decision log |
| `docs/adr/` | Architecture decision records |
| `docs/standards/agent-design-standard.md` | Rules every agent follows |
| `docs/specs/` | One spec per agent (start from `_TEMPLATE.md`) |
| `schemas/` | JSON Schemas for the shared contracts, with examples |
| `Brewfile` | Local toolchain for building and testing the agents |

## Development

```bash
brew bundle --file=Brewfile
claude plugin validate --strict .
check-jsonschema --check-metaschema schemas/*.schema.json
```

## Security

Please report vulnerabilities privately; see [SECURITY.md](https://github.com/Secure-SDLC-Agents/.github/blob/main/SECURITY.md).

## License

[Apache-2.0](LICENSE)
