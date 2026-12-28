# Decision log

Decisions from the master plan (§15). On 2026-12-02 the owner accepted the recommended defaults. Architecture decisions with trade-offs are written up as ADRs in [`adr/`](adr/).

| ID | Decision | Status | Notes |
|---|---|---|---|
| D1 | Brand and naming: working brand **SDLC Agents**; repositories named `sdlc-<domain>`; hub `sdlc-hub` | Accepted | Plugin names are short (`sdlc`, `appsec`, `iac` …) so commands read `/appsec:review`. See ADR-0002. |
| D2 | GitHub owner: a new free GitHub **organization**, not the owner's personal account | Done (2026-12-02) | Reasons: a project identity separate from personal app repositories, team roles and CODEOWNERS teams, organization security policies, and no later migration of every linked app's marketplace address. The name `sdlc-agents` is taken; `secure-sdlc-agents` was free on 2026-12-02. Plan: **GitHub Free**, confirmed by the owner on 2026-12-02. The agent repositories are public, so Free already gives rulesets, code owners, environments, secret scanning with push protection, CodeQL and free standard Actions runners; GitHub Team mainly adds those features to private repositories, and a solo maintainer cannot approve their own PRs anyway. Upgrade later if repositories must stay private with enforced rules, a collaborator joins private work, or private repositories need Secret Protection or Code Security. Created as `Secure-SDLC-Agents` with 2FA required, a `maintainers` team and a `main` ruleset in every repository. |
| D3 | Visibility: **public from the first commit** (revised 2026-12-02; was "private first, public at v1.0") | Accepted | GitHub Free gives rulesets, secret scanning with push protection and code scanning only to public repositories, and the repositories hold no secrets or private data. The release checklist (plan §12) now gates each v1.0 release instead of visibility. |
| D4 | License: Apache-2.0 | Accepted | |
| D5 | Golden path for v1: TypeScript/Node + PostgreSQL + Docker + GitHub Actions + AWS (ECR → EC2/docker compose through SSM) + Terraform | Accepted | Other runtimes, languages and clouds come later as skills. |
| D6 | Pilot: a new small reference app, `sdlc-reference-app` | Accepted | Created with `/sdlc:init` in Phase 5 (was Phase 1; moved by D16). |
| D7 | Dedicated AWS sandbox account for agent testing, with a budget alarm | Accepted, needed before anything deploys to AWS (Phase 5 at the earliest) | Never test agents against production accounts. |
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

## Decisions added during Phases 1 and 2

| ID | Decision | Status | Source |
|---|---|---|---|
| D15 | Gate policy: at the `high` assurance level a medium finding blocks only with `confidence: high`. Blocking findings block every gate. CORE-001, CORE-002 and CORE-005 cannot be accepted as a risk. A control that cannot be checked makes the gate `incomplete`, never `pass` | Accepted (2026-12-05) | `sdlc-core` v0.1.0, [standard §7](standards/agent-design-standard.md#7-findings-and-severity) |
| D16 | **Option B: build only what is missing.** Use official and well-maintained public plugins where they fit, with a thin layer that maps their results to our controls, findings and gates. The M1 checkpoint decides which later agents are worth building | Accepted (2026-12-07) | [Plan §5.3 and §10](MASTER-PLAN.md#10-roadmap) |
| D17 | **No model calls in CI and no extra paid usage.** Evals run on the owner's machine with `claude plugin eval`, inside the Claude plan, before a release. CI runs free, deterministic tools only: no API key, no `claude-code-action` | Accepted (2026-12-07) | [Plan §9](MASTER-PLAN.md#9-how-each-agent-is-built-agent-development-lifecycle), [standard §9](standards/agent-design-standard.md#9-evals-evals) |
| D18 | Third-party plugins are installed, never copied: license checked, hooks and scripts read, pinned to a reviewed commit SHA, no paid services | Accepted (2026-12-07) | [Plan §5.3](MASTER-PLAN.md#53-public-plugins-to-build-on) |
| D19 | Helpers stay in `bin/`. claude.ai and Cowork do not install a plugin that has this folder; our target is Claude Code. Revisit if we want to publish there | Accepted (2026-12-22) | [ADR-0003 amendment](adr/0003-helper-scripts-and-shared-contracts.md#amendments) |
| D20 | New plugins write slash commands as skills (`skills/<verb>/SKILL.md`), because Claude Code documents `commands/` as the older format. `sdlc-core` keeps `commands/`, which still works; moving it later does not change a command's name | Accepted (2026-12-22) | [Standard §4](standards/agent-design-standard.md#4-slash-commands-skillsverbskillmd) |

## Decisions added during Phase 3

| ID | Decision | Status | Source |
|---|---|---|---|
| D21 | **Public plugins for M1.** `architect` wraps Grim Prompter for the threat model, on trial, and builds requirements and ADRs. `appsec` keeps `security-guidance` with its model reviews off, set in the app's `.claude/settings.json` before the plugin is enabled, and only reads `claude-security` reports that the user produces. `testing` and `cicd` are our own thin layers on the stack's test tools and the guardrails | Accepted (2026-12-28) | [Comparison §1 to §4](public-plugins.md#1-decisions) |
| D22 | Third-party plugins are pinned with a `sha` entry in our own marketplace, because the official marketplace cannot be pinned. An entry is added when something starts to use it. Exception to D18: `claude-security` stays in Anthropic's marketplace, unpinned and with auto-update off, because of its license | Accepted (2026-12-28) | [Comparison §8](public-plugins.md#8-how-we-pin-third-party-plugins) |

## Decisions added during Phase 4

| ID | Decision | Status | Source |
|---|---|---|---|
| D23 | **A finding's id stands for the flagged code, not for its line number.** With the line number in the id, an exception stopped matching when code above it moved, and it silently accepted another problem on the same line, for example a second leaked key. Every id changes once, before the first release that lets exceptions decide a CI result | In use since 2026-12-29. The owner agreed to a fix; its details are open to their review | [Standard §7](standards/agent-design-standard.md#7-findings-and-severity), [template #7](https://github.com/Secure-SDLC-Agents/sdlc-plugin-template/pull/7), [guardrails #3](https://github.com/Secure-SDLC-Agents/sdlc-guardrails/pull/3) |
