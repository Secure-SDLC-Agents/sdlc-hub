# Public plugin comparison for M1

Result of Phase 3 ([plan §10](MASTER-PLAN.md#10-roadmap)): which public Claude Code plugins the four M1 plugins build on, and which ones we skip. Decisions D21 and D22 in the [decision log](DECISIONS.md) come from this page.

Checked on 2026-12-25. Re-check a plugin before its pin moves, and before the spec of the plugin that uses it is approved.

## 1. Decisions

**Keep** means install it as it is. **Wrap** means our plugin starts it and maps its result. **Read** means the user runs it, and our plugin only reads the report file. **Optional** means useful for some apps, with no gate depending on it. **Build** means we write that part ourselves.

| Domain | Decision | Our part |
|---|---|---|
| `architect` | **Wrap** Grim Prompter for the threat model, on trial. **Build** requirements and ADRs. | Collect the design documents, rate each threat with the owner, write findings and evidence for the design gate |
| `appsec` | **Keep** `security-guidance` with its model reviews off. **Read** `claude-security` reports. SAST, dependency and secret scans come from the guardrails. | Map results to controls, set severity, triage into the gate |
| `testing` | **Build.** No public plugin produces evidence a gate can check. **Optional:** `pr-review-toolkit` | Test strategy, gap check, evidence for the `TEST` controls |
| `cicd` | **Build** on `sdlc-guardrails`, zizmor and actionlint. **Optional:** `agentic-actions-auditor`, only for apps whose workflows run AI agents | Pipeline setup, audit, evidence for the build and release gates |

## 2. How we compared

- We read the manifest, hooks, scripts, skills and license of each repository at the commit in §3, and searched the 316 entries of Anthropic's official marketplace for each domain.
- **No plugin was installed or run.** Coverage and behaviour come from the source and the README, and we did not measure model usage.
- We ran the free scanners on the demo app of `Kaademos/secure-sdlc-agents`, which has 16 seeded flaws and 10 safe look-alikes (§5).
- We ran our SARIF converter on real scanner output, and on hand-made files in the shape that `claude-security` writes (§6).

## 3. Chosen plugins

| Plugin | Reviewed commit | License | Hooks | Data that leaves the machine |
|---|---|---|---|---|
| Grim Prompter ([`jmanico/grim-prompter`](https://github.com/jmanico/grim-prompter)) | `c18d74e68975a6dc19a47a59a1c70f1caaa3a63e` | MIT | None | None beyond the normal Claude session |
| `security-guidance` 2.0.27 ([official marketplace](https://github.com/anthropics/claude-plugins-official)) | `c9308d8f85c0dd11919e9c9620743e5246980241` | Apache-2.0 | Session start, prompt, edits, `git commit` and `git push`, end of turn | Diffs to the Claude API, only when its model reviews are on. Usage counts, without code or file names, through Claude Code's own metrics unless `DISABLE_TELEMETRY=1` |
| `claude-security` 0.13.1 (official marketplace) | `c9308d8f85c0dd11919e9c9620743e5246980241` | Anthropic, all rights reserved | A guard for its own agents, a banner, usage metrics, a scan tip, and a live view module (`live_view`, on by default) | Normal Claude session; metrics unless `DISABLE_TELEMETRY=1` |
| `pr-review-toolkit` 1.0.1 (official marketplace), optional | `c9308d8f85c0dd11919e9c9620743e5246980241` | Apache-2.0 | None | Normal Claude session |
| `agentic-actions-auditor` 1.3.2 ([`trailofbits/skills`](https://github.com/trailofbits/skills)), optional | `c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5` | CC-BY-SA-4.0 | None | Normal Claude session |

### Grim Prompter (`architect`)

- Works from any material about the system, including a design description or a diagram, so it can run before code exists. It has 36 architecture workflows and 29 method and analysis prompts, STRIDE and LINDDUN among them.
- Writes a Markdown report and a JSON model with stable threat IDs, evidence and status into `threat-model/<date>-<mode>/`. That is easier to map than a Markdown-only report.
- **Keep the raw report out of Git.** It describes open threats in detail, and its folder is not ignored by default. Add `threat-model/` to the app's `.gitignore` before the first run. Commit only a reviewed summary as gate evidence (`docs/sdlc/03-threat-model.md`), without attack details for threats that are still open.
- It never invents a risk rating. Our design gate needs one, so `architect` asks the owner to rate each threat.
- **Risks:** the repository is two months old and has one contributor. A quick run loads about 11,000 words of instructions before it reads the design.
- **Trial:** it has no plugin manifest. Claude Code documents that a repository with a `skills/` folder can still be installed through a marketplace entry, but we have not installed it. The `architect` spec starts with one run on the reference app's design. If the install or the result is not good enough, `architect` gets its own short STRIDE skill.

### `security-guidance` (`appsec`, and the reference app)

- Three layers: about 37 patterns that warn on risky edits, a model review of the diff when a turn ends, and a model review on commit and push. A local scan of each commit for live keys needs no model.
- **Set `ENABLE_CODE_SECURITY_REVIEW=0` before the plugin is enabled.** The model reviews are on by default, start by themselves, send diffs to the Claude API and use the Claude plan; the README's example costs about $0.19 at list price per review. With this switch the patterns and the key scan stay on, and the Agent SDK (about 450 MB) is not needed.
- The switch goes into the app's `.claude/settings.json`, in the same change that enables the plugin:

  ```json
  {
    "env": { "ENABLE_CODE_SECURITY_REVIEW": "0" },
    "enabledPlugins": { "security-guidance@sdlc-hub": true }
  }
  ```

  Install it with `--scope project`. A copy installed for the user also runs in repositories that do not have the switch.
- Do not set `ENABLE_COMMIT_REVIEW=0`: that also turns the key scan off.
- It does not replace our `secret-scan-on-write` hook. Ours blocks before a file is written; its key scan runs after a commit.

### `claude-security` (`appsec`)

- Scans a repository or a change with several agents that challenge each finding, triages other scanners' SARIF, and suggests patches. It covers what rules cannot see, such as missing authorization and business-logic flaws.
- A change scan takes minutes to tens of minutes, a full scan can take over an hour, and both use the Claude plan. It asks once before it starts. Run it before a gate, not on every PR. Its CI action is out (decision D17).
- **License limit.** It may be installed and run for internal use with Claude Code. It may not be made available to others, or used "with, or to develop" a non-Anthropic product. We read this cautiously (it is not legal advice): we do not list it in our marketplace, start it from our plugin or depend on it. Each user installs it from Anthropic's marketplace and runs it, and `appsec` reads the SARIF file like that of any other scanner.
- **Live view.** This module runs inside Claude Code's own process, without a sandbox, in every session that has the plugin. During a scan it sees the agents' prompts and answers and reads the scanned files and your Claude Code settings. Its documentation says that it uses no network. Turn the `live_view` option off if you do not need it.
- **Updates.** It cannot be pinned (§8), and Anthropic's marketplace updates by itself by default. Turn auto-update off for that marketplace (`/plugin`, Marketplaces), and read the changed hooks and scripts before you update.
- Its `threat-model` command reads existing code and only a user can start it. It fits a refresh after the code exists, not the design phase.

### Optional plugins

- `pr-review-toolkit`: its `pr-test-analyzer` agent rates missing tests from 1 to 10. That is advice, not evidence for a gate.
- `agentic-actions-auditor`: covers only workflows that run AI agents.

## 4. Skipped plugins

| Plugin | Why we skip it |
|---|---|
| Trail of Bits `static-analysis` | Good Semgrep and CodeQL skills, but the guardrails already run these scans in CI. Install it by hand for a deep review. |
| Trail of Bits `supply-chain-risk-auditor` | Reads `package-lock.json`, but not `pnpm-lock.yaml`, `yarn.lock` or `poetry.lock`. OSV-Scanner in the guardrails covers these. |
| Trail of Bits `mutation-testing` | Uses mewt and muton. Our stack needs Stryker. |
| [OWASP Secure Agent Playbook](https://github.com/OWASP/secure-agent-playbook) (`65d4efd`, CC-BY-4.0) | Its ASVS references mix versions. The code-review procedure and the requirements skill call V6 "Cryptography", as ASVS 4 did, while its own ASVS 5.0 data has V6 as Authentication. Its web review uses the Top 10 of 2021. Our controls need correct 5.0 references. Look at it again for `aisec`. |
| [Secure SDLC Agents](https://github.com/Kaademos/secure-sdlc-agents) (`57165e1`, MIT) | The closest project to ours. Its gate checks fixed Markdown files and blocks only critical findings by default; ours has findings, exceptions and assurance levels. See §7 for what we take from it. |
| [Semgrep Guardian](https://github.com/semgrep/guardian) (`ddfd602`, was `semgrep/mcp-marketplace`) | Runs compiled binaries in hooks, sends file contents to Semgrep, asks for a login, and updates its own binary, so a commit pin does not hold it. License: all rights reserved. The guardrails use the free Semgrep CE. |
| [StackHawk `hawkscan`](https://github.com/stackhawk/agent-skills) (`c8c7b03`, MIT) | Needs a StackHawk account and API key. The guardrails plan on OWASP ZAP. |
| [secfoo](https://github.com/secfoo-com/secfoo) (`b181a44`, MIT) | Can review a design, but it is a whole platform with its own findings store and gate. Its hooks call a separate command-line tool on every Bash call and edit. |
| [tachi](https://github.com/davidmatousek/tachi) (`1d31e50`, Apache-2.0) | Threat models from an architecture description, but it is installed by copying more than 20 agents and 15 scripts into the app. We install plugins and never copy them (D18). |
| `superpowers` (MIT) | Has a test-driven-development skill, but a session hook brings its own workflow, which competes with `sdlc`. |
| `mattpocock-skills` (MIT) | Has a `tdd` skill and no hooks that we found. It is a way of working, not evidence for a gate. |
| `engineering` (Anthropic, Apache-2.0) | General ADR and test-strategy skills, with no evidence format. |
| Commercial security plugins in the official marketplace (for example Aikido, Endor Labs, SonarQube, 42Crunch, NightVision) | They need a vendor account (D18). Not reviewed further. |

We found no plugin in the official marketplace for GitHub Actions hardening.

## 5. What the free scanners find

Semgrep CE 1.187.0, Gitleaks 8.30.1 and Trivy 0.76.2 on the demo app. A result counts as a hit when it is within two lines of a seeded flaw.

| Scanner | Seeded flaws found (of 16) | Look-alikes flagged (of 10) |
|---|---|---|
| Semgrep CE, `p/default` | 4 | 0 |
| Semgrep CE, `p/javascript`, `p/nodejs` or `p/owasp-top-ten` | 2 each, all among the 4 above | 0 |
| Semgrep CE, `p/security-audit` | 0 | 0 |
| Gitleaks | 0 | 0 |
| Trivy (secrets, configuration, dependencies) | 0 | 0 |

- Semgrep found the weak password hash, the open redirect, the mass assignment and the path traversal. It missed the SQL injection, the command injection, the SSRF, three of the four authorization flaws and both business-logic flaws.
- Gitleaks missed the hard-coded fallback for the token signing key.
- This is one small JavaScript app, so it is not a rate for real projects. It does show that a clean scan is not a security review. `appsec` needs a reviewer that understands authorization, and a gate must not present a clean scan as more than it is.

## 6. What our converter must handle

`sarif_to_findings.py` in `sdlc-plugin-template` produced schema-valid findings for every file we tried, but some of them were wrong. **All rows were fixed on 2026-12-28**, each with a test ([PR 4](https://github.com/Secure-SDLC-Agents/sdlc-plugin-template/pull/4)). The converter can now change a rule's severity; the entry for the MD5 rule belongs in the control map of the repository that runs Semgrep.

| Input | What happened | Needed |
|---|---|---|
| `claude-security` SARIF | Critical becomes `high`, and confidence is always `medium`, because the real values are in `properties.claudeSecurityPlugin`. A `baseline` gate, which blocks only critical, would let a critical finding through. | Read severity and confidence from that property |
| `claude-security` change scan that also reports older findings | A finding that was there before the change has `level: note`, so it becomes `low`. An old critical SQL injection would pass every gate. | Use the real severity, as above, and say in the evidence that it is older than the change. The gate treats it like any other finding (D15): fix it, or accept the risk with an owner and an end date |
| Results with `kind: pass` or `notApplicable` | They become findings | Skip every result whose `kind` says it is not a failure |
| Semgrep CE | All four results became `medium`, including the unsalted MD5 password hash that the demo app rates critical. A `standard` gate would pass. | Severity overrides per rule in the control map |
| Semgrep CE titles | "Semgrep Finding: `<rule id>`" | Use the result's message when the rule has no real title |

Work on phase 4 found three more, also fixed on 2026-12-28:

- zizmor states its confidence in a property of each result, and we ignored it ([PR 5](https://github.com/Secure-SDLC-Agents/sdlc-plugin-template/pull/5)).
- Semgrep states its confidence in a tag, and we read its `precision`, which is `very-high` for every rule ([PR 6](https://github.com/Secure-SDLC-Agents/sdlc-plugin-template/pull/6)).
- Results with a suppression, such as a `nosemgrep` comment, were dropped, so a pull request could hide its own problem from the gate (PR 6).

The two `claude-security` rows come from hand-made files. Repeat them with a real report before `appsec` relies on them.

## 7. What we take from Secure SDLC Agents

- **ASVS reference check.** Its `asvs verify` command checks, without a model, that each cited ASVS 5.0.0 requirement exists. `architect` can call it as an external tool at a pinned version; the `architect` spec decides. It proves that a reference exists, not that it is the right one.
- **Published limits.** It publishes the detection and false-positive rates of its own checks. We do the same for our hooks and guardrails.
- **What agents add.** In its benchmark, configured agents found no more flaws than a plain agent (all 16 in both cases). The gain was in correct ASVS references: 76 of 79 against 0 of 45. This supports Option B: our value is traceability and enforced gates, not another reviewer prompt.

## 8. How we pin third-party plugins

Anthropic's official marketplace cannot be pinned to a commit: Claude Code refuses a commit SHA in `ref` for a marketplace with a reserved name, that repository has no tags, and its auto-update is on by default. Pinning a whole third-party marketplace works, but every app would then carry its own list of pins.

So a third-party plugin gets an entry with a `sha` in our own marketplace (decision D22):

```json
{
  "name": "security-guidance",
  "description": "Anthropic's security warnings on edits and commits, pinned to a reviewed commit.",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/anthropics/claude-plugins-official.git",
    "path": "plugins/security-guidance",
    "sha": "c9308d8f85c0dd11919e9c9620743e5246980241"
  }
}
```

- The entry only points to the original repository. We copy nothing.
- One reviewed PR in this repository moves a pin. Read the diff of the hooks and scripts first.
- **Merging that PR does not update any app.** Each app pins this repository to a commit of its own ([ADR-0001](adr/0001-claude-code-plugins-and-marketplace.md)), so it keeps the old plugin until its `ref` moves and its developers update the plugin. `/sdlc:upgrade` is planned for this; until then it is a manual change in each app. When a pin moves because of an unsafe plugin, update every app that uses it.
- Claude Code replaces an installed copy only when the plugin's version changes. If a new commit has the same version, an update does nothing: remove the plugin, install it again, and check the commit in `installed_plugins.json`.
- Our plugins can name the entry in `dependencies`, because Claude Code looks a dependency up in the marketplace of the plugin that declares it.
- An entry is added when a plugin or the reference app starts to use it, not before.
- `claude-security` is the exception, because of its license (§3). It stays in Anthropic's marketplace and cannot be pinned.

`claude plugin validate --strict` accepts entries of this form. Installing from one is not tested yet.

## 9. Open checks

| Check | When |
|---|---|
| Install `security-guidance` from a pinned entry; confirm that no model review starts with the switch from §3, and what happens when the user already has the official copy | Phase 5, reference app |
| Trial run of Grim Prompter on the reference app's design | Start of the `architect` spec |
| Real `claude-security` change scan: usage, time and SARIF mapping | Start of the `appsec` spec; the owner runs it, inside the Claude plan |
