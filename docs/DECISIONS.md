# Decision log

Decisions from the master plan (§15). On 2026-12-02 the owner accepted the recommended defaults. Architecture decisions with trade-offs are written up as ADRs in [`adr/`](adr/).

| ID | Decision | Status | Notes |
|---|---|---|---|
| D1 | Brand and naming: working brand **SDLC Agents**; repositories named `sdlc-<domain>`; hub `sdlc-hub` | Accepted | Plugin names are short (`sdlc`, `appsec`, `iac` …) so commands read `/appsec:review`. See ADR-0002. |
| D2 | GitHub owner: a new free GitHub **organization**, not the owner's personal account | Done (2026-12-02) | Reasons: a project identity separate from personal app repositories, team roles and CODEOWNERS teams, organization security policies, and no later migration of every linked app's marketplace address. The name `sdlc-agents` is taken; `secure-sdlc-agents` was free on 2026-12-02. Plan: **GitHub Free**, confirmed by the owner on 2026-12-02. The agent repositories are public, so Free already gives rulesets, code owners, environments, secret scanning with push protection, CodeQL and free standard Actions runners; GitHub Team mainly adds those features to private repositories, and a solo maintainer cannot approve their own PRs anyway. Upgrade later if repositories must stay private with enforced rules, a collaborator joins private work, or private repositories need Secret Protection or Code Security. Created as `Secure-SDLC-Agents` with 2FA required, a `maintainers` team and a `main` ruleset in every repository. |
| D3 | Visibility: **public from the first commit** (revised 2026-12-02; was "private first, public at v1.0") | Accepted | GitHub Free gives rulesets, secret scanning with push protection and code scanning only to public repositories, and the repositories hold no secrets or private data. The release checklist (plan §12) now gates each v1.0 release instead of visibility. |
| D4 | License: Apache-2.0 | Accepted | |
| D5 | Golden path for v1: TypeScript/Node + PostgreSQL + Docker + GitHub Actions + AWS (ECR → EC2/docker compose through SSM) + Terraform | Accepted | Other runtimes, languages and clouds come later as skills. |
| D6 | Pilot: a new small reference app, `sdlc-reference-app` | Accepted | Created with `/sdlc:init` in Phase 1. |
| D7 | Dedicated AWS sandbox account for agent testing, with a budget alarm | Accepted, needed by Phase 5 | Never test agents against production accounts. |
| D8 | AI tool scope: Claude Code first; also generate AGENTS.md for portability | Accepted | |
| D9 | Cadence: about 3 sessions a week, one agent at a time | Accepted | |
| D10 | Language: explanations to the owner in Roman Urdu mixed with English; code, docs and commits in English | Accepted | For public users, `communication.explain_language` in the profile sets this. |

## Decisions added during Phase 0

| ID | Decision | Status | Source |
|---|---|---|---|
| D11 | Distribution and linking through a Claude Code plugin marketplace with SHA-pinned entries | Accepted | [ADR-0001](adr/0001-claude-code-plugins-and-marketplace.md) |
| D12 | One repository per agent; SemVer; releases tagged `<plugin>--v<version>` with `claude plugin tag` | Accepted | [ADR-0002](adr/0002-repository-per-agent-naming-and-versioning.md) |
| D13 | Contracts as JSON Schema 2020-12 kept in `sdlc-hub/schemas/`; helper scripts in Python 3.9+ standard library only, exposed through each plugin's `bin/` | Accepted | [ADR-0003](adr/0003-helper-scripts-and-shared-contracts.md) |
| D14 | Organization-wide community files (code of conduct, contributing, security policy, issue forms) live in the organization's `.github` repository | Accepted | Local folder `dot-github/` |
