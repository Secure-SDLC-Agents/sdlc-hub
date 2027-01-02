# sdlc-hub

Marketplace and home of **SDLC Agents**: Claude Code plugins that apply secure SDLC and AIDLC practices to any application. The plan covers architecture and threat modeling, application security, testing, QA, CI/CD and supply-chain security, Terraform and IaC security, cloud, network and OS hardening, release engineering, SRE, AI/LLM security, and privacy and compliance.

> **Status:** Released are the core plugin `sdlc` in version 0.2.0, and the CI workflows `sdlc-guardrails` and the domain plugins `architect`, `appsec`, `testing` and `cicd` in version 0.1.0. Next, the reference app uses them in each phase. See the [roadmap](docs/MASTER-PLAN.md#10-roadmap).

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

We build only what is missing. Where a good public plugin exists, ours is a thin layer that connects it to the controls and gates ([plan §5.3](docs/MASTER-PLAN.md#53-public-plugins-to-build-on)). "M1 decides" means that a checkpoint after the first five plugins decides whether to build it.

| Repository | Plugin | Purpose | Status |
|---|---|---|---|
| `sdlc-core` | `sdlc` | Orchestrator: init, gates, status, safety hooks, control catalog | released: [`sdlc--v0.2.0`](https://github.com/Secure-SDLC-Agents/sdlc-core/releases/tag/sdlc--v0.2.0) ([spec](docs/specs/sdlc-core.md)) |
| `sdlc-guardrails` | none: reusable workflows | Fast CI checks: secrets, static analysis, dependencies, workflow security, lint, types and tests | released: [`v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-guardrails/releases/tag/v0.1.0) ([spec](docs/specs/sdlc-guardrails.md)) |
| `sdlc-reference-app` | none: an application | The pilot application that uses all of the above | [in development](https://github.com/Secure-SDLC-Agents/sdlc-reference-app) |
| [`sdlc-architect`](https://github.com/Secure-SDLC-Agents/sdlc-architect) | `architect` | Requirements, architecture, ADRs, threat modeling | released: [`architect--v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-architect/releases/tag/architect--v0.1.0) ([spec](docs/specs/sdlc-architect.md)) |
| [`sdlc-appsec`](https://github.com/Secure-SDLC-Agents/sdlc-appsec) | `appsec` | Code review for security, triage and fixes | released: [`appsec--v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-appsec/releases/tag/appsec--v0.1.0) ([spec](docs/specs/sdlc-appsec.md)) |
| [`sdlc-testing`](https://github.com/Secure-SDLC-Agents/sdlc-testing) | `testing` | Test strategy, missing tests, test evidence for the gate | released: [`testing--v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-testing/releases/tag/testing--v0.1.0) ([spec](docs/specs/sdlc-testing.md)) |
| [`sdlc-cicd`](https://github.com/Secure-SDLC-Agents/sdlc-cicd) | `cicd` | CI that cannot be skipped, safe deployments, pipeline review | released: [`cicd--v0.1.0`](https://github.com/Secure-SDLC-Agents/sdlc-cicd/releases/tag/cicd--v0.1.0) ([spec](docs/specs/sdlc-cicd.md)) |
| `sdlc-iac` | `iac` | Terraform engineering and IaC security | M1 decides |
| `sdlc-cloud` | `cloud` | Cloud architecture and posture (AWS first) | M1 decides |
| `sdlc-netsec` | `netsec` | Network security | M1 decides |
| `sdlc-hardening` | `hardening` | OS, host and container hardening | M1 decides |
| `sdlc-qa` | `qa` | QA, E2E, performance, accessibility | M1 decides |
| `sdlc-release` | `release` | Deployment and release engineering | M1 decides |
| `sdlc-sre` | `sre` | SLOs, observability, incidents, DR, AIOps | M1 decides |
| `sdlc-aisec` | `aisec` | AI/LLM security and LLMOps | M1 decides |
| `sdlc-grc` | `grc` | Privacy and compliance | M1 decides |

## Repository contents

| Path | Contents |
|---|---|
| `.claude-plugin/marketplace.json` | Marketplace catalog; every plugin pinned to a reviewed tag and commit |
| `docs/MASTER-PLAN.md` | Goals, architecture, agent catalog, roadmap |
| `docs/DECISIONS.md` | Decision log |
| `docs/public-plugins.md` | Public plugin comparison: what the M1 plugins build on, and why |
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
