# ADR-0002: One repository per agent; naming, versioning and releases

- Status: Accepted
- Date: 2026-12-02
- Deciders: repository owner

## Context

The owner wants every agent in its own GitHub repository so that any of them can be made public independently. With 18 or more repositories maintained by one person, naming, versioning and releases have to be uniform and mostly automated.

## Decision

### Names

| Thing | Convention | Example |
|---|---|---|
| Repository | `sdlc-<domain>` | `sdlc-appsec` |
| Plugin `name` (command namespace) | short kebab-case domain | `appsec` → `/appsec:review` |
| Orchestrator plugin | `sdlc` in repository `sdlc-core` | `/sdlc:init` |
| Subagent | `<role>` | `appsec-reviewer` |
| `bin/` executable | `<plugin>-<verb>` | `appsec-findings` |
| Control IDs | `<DOMAIN>-<NNN>` | `APPSEC-012` |

Domain prefixes: `CORE`, `ARCH`, `APPSEC`, `TEST`, `CICD`, `IAC`, `CLOUD`, `NET`, `HARD`, `QA`, `REL`, `SRE`, `AI`, `GRC`.

### Versions and releases

1. SemVer in `plugin.json` `version`. A breaking change to a command, an output schema or a control ID is a major bump.
2. Changes reach `main` only through PRs, using Conventional Commits.
3. After merge, the release is tagged with `claude plugin tag --push`, which creates `<plugin>--v<version>`. Plugin dependency ranges resolve against tags in exactly this form.
4. `CHANGELOG.md` follows Keep a Changelog; each tag gets a GitHub Release.
5. A PR in `sdlc-hub` then moves that plugin's marketplace entry to the new tag and commit SHA. That PR is the reviewable promotion step.
6. `engines.claude-code` in each `plugin.json` holds the minimum Claude Code version the plugin was tested with.

### Independence

Domain plugins **do not** declare a hard `dependencies` entry on `sdlc-core`. Claude Code supports plugin dependencies, but a hard dependency would force the orchestrator and its hooks onto someone who only wants, for example, the Terraform security agent. Each domain plugin carries a vendored copy of the shared contracts (ADR-0003) and works alone; when `sdlc-core` is installed it aggregates their output.

### Shared scaffolding

- `sdlc-plugin-template` is a GitHub template repository. Every agent repository starts from it.
- The organization's `.github` repository provides default community files (code of conduct, contributing guide, security policy, issue forms).
- Every repository gets the same ruleset: PR required, required status checks, no force pushes, no deletion of `main`.

## Consequences

- Releasing one agent takes two PRs (agent repository, then hub). That is the price of independent, reviewable releases.
- Contract copies can drift; ADR-0003 adds a CI check for that.
- Renaming a plugin later breaks every app's `enabledPlugins` key, so names are fixed when an agent's spec is approved.
