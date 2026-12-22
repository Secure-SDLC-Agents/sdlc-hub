# ADR-0003: Helper scripts and shared contracts

- Status: Accepted, amended 2026-12-22 (see [Amendments](#amendments))
- Date: 2026-12-02
- Deciders: repository owner

## Context

Separate repositories must exchange data: the app profile, SDLC state, findings, the control catalog and risk exceptions. Plugins also need small deterministic scripts (normalising scanner output, guard hooks), and those scripts must run on any machine that runs Claude Code, without installing extra packages.

## Decision

### Contracts

| Contract | File in the app | Format | Schema |
|---|---|---|---|
| App profile | `.sdlc/profile.yaml` | YAML (edited by people) | `schemas/profile.schema.json` |
| SDLC state | `.sdlc/state.yaml` | YAML | `schemas/state.schema.json` |
| Findings | `.sdlc/findings/<agent>.json` (git-ignored) | JSON (written by tools) | `schemas/findings.schema.json` |
| Risk exceptions | `.sdlc/exceptions.yaml` | YAML | `schemas/exceptions.schema.json` |
| Control catalog | `catalog/<domain>.yaml` in `sdlc-core` | YAML | `schemas/catalog.schema.json` |

- Schemas use JSON Schema draft 2020-12 with URN ids (`urn:sdlc-agents:schema:<name>:v1`), so they do not depend on the organization name.
- Every file carries a `schema` field such as `sdlc-profile/v1`. A breaking change creates `v2`, and agents read both during a transition.
- `sdlc-hub/schemas/` is the canonical copy. Each plugin vendors the schemas it uses in its own `schemas/` folder and records the hub commit in `schemas/SOURCE`. A CI job in the plugin repository fails when a vendored copy differs from that hub commit.
- Findings ids are stable fingerprints (`<DOMAIN>-F-<12 hex>`), so a finding keeps its id across runs and exceptions can point at it.

### Applicability expressions

A control's `applies_when` is a small boolean expression over profile fields, for example `exposure == "internet" and data.pii`. Allowed: dotted field paths, string/number/boolean literals, `==`, `!=`, `in`, `includes`, `and`, `or`, `not`, parentheses. Empty means "always applies". The coverage auditor evaluates it; CI evaluates it with a real YAML parser. *(Amended: item 1.)*

### Helper scripts

- **Python 3.9 or newer, standard library only.** macOS ships Python 3.9 with the Xcode command-line tools, and Linux CI runners have newer versions. No `pip install` at run time.
- POSIX `sh` only for trivial wrappers.
- Scripts are exposed through the plugin's `bin/` folder, because `CLAUDE_PLUGIN_ROOT` is not set in Bash-tool commands. *(Amended: item 3.)*
- The standard library has no YAML parser, so local scripts handle JSON and SARIF. YAML-heavy logic (catalog × profile) is done by the agent or in CI, where PyYAML and `check-jsonschema` are installed. *(Amended: items 1 and 2.)*
- A script that needs a scanner checks whether it is installed and, if not, reports `tool not installed` with an install hint. Scripts never install tools themselves.
- Scripts never copy code snippets from scanner output into findings, because secret scanners put the secret value there.
- Tests use the standard `unittest` module and run in CI.

## Consequences

- No third-party Python dependencies on users' machines, at the cost of writing some parsing code ourselves.
- People can still edit YAML comfortably; machines exchange JSON.
- Schema changes are deliberate and versioned, and vendored copies are checked in CI.

## Amendments

**2026-12-22**, after `sdlc-core` v0.1.0:

1. **Local scripts read YAML.** `sdlc-validate`, `sdlc-controls` and `sdlc-gate` need the profile, the state and the exceptions, so the owner chose a strict parser for the YAML subset these files use (`sdlc-core` spec §11, decision 1). `scripts/yaml_subset.py` rejects anything outside the subset, and anything that YAML 1.1 and 1.2 parsers read differently, with a line number. `applies_when` is evaluated by code (`scripts/applies_when.py`, through `sdlc-controls`), not by an agent.
2. **PyYAML is a cross-check in CI only.** CI confirms that the subset parser reads the catalog, the test fixtures and thousands of random documents exactly as PyYAML does. `catalog/catalog.json` is generated from the YAML files with the subset parser.
3. **`bin/` stays, with a fallback** (decision D19). A component runs the bare helper name first. When the shell answers `command not found`, it runs `${CLAUDE_PLUGIN_ROOT}/bin/<helper>`, which Claude Code turns into a full path (ADR-0001, updated facts). It never looks for the helper in another folder, such as a `bin/` in the project. claude.ai and Cowork do not install plugins with a `bin/` folder; if we ever publish there, the helpers move to `scripts/` and are run by path.
4. **Helper input is one argument on one line** (`--request '<JSON>'`), because no permission rule matches a heredoc. Standard input stays supported.
