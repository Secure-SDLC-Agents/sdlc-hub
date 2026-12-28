# Spec: `sdlc-guardrails` (reusable workflows)

- Status: **Approved** (2026-12-29, repository owner). Released as `v0.1.0` on 2026-12-29
- Phase: 4 ([master plan §10](../MASTER-PLAN.md#10-roadmap))
- Owner: repository owner

This repository is not a plugin. It has no agents, skills or evals, so those sections of the template are left out.

## 1. Mission

Every linked app gets the same fast security and quality checks on each pull request, and those checks enforce the catalog's `ci:*` controls. They are deterministic and free, and they call no model (D17).

## 2. Scope of v0.1

| In scope | Out of scope (and who owns it) |
|---|---|
| Fast tier: secrets, static analysis, dependencies, workflow security, lint, type check, unit tests | Deep and release tiers: CodeQL, image and IaC scans, SBOM, DAST (`sdlc-guardrails` v0.2 and later) |
| Scanner results as `sdlc-findings/v1` | What the findings mean and how to fix them (`appsec`, `cicd`, `testing`) |
| Example caller workflow | Writing it into an app (`/cicd:setup`, phase 6) |

**Existing tools considered**

| Tool | Decision |
|---|---|
| Gitleaks, Semgrep CE, OSV-Scanner, zizmor, actionlint | Used, as container images pinned by digest |
| The scanners' own GitHub Actions | Not used. Each has its own rules for what fails a build; we need one policy and one report format |
| CodeQL | Later, deep tier: free only for public repositories |

## 3. When it runs

- On every pull request and on every push to the default branch, through a caller workflow in the app.
- On a developer's machine with Docker, through `scripts/scan.py`.
- Its results count for the implementation and build gates.

## 4. Inputs

- `.sdlc/profile.yaml`: the assurance level and the visibility. An app without it is not linked, and the scan fails with that reason.
- `.sdlc/exceptions.yaml`: accepted risks. An exception names a finding by its id, and the id stands for the flagged code ([standard §7](../standards/agent-design-standard.md#7-findings-and-severity)).
- `node-quality.yml` inputs: folder, Node.js version and script names.

## 5. Outputs

- `.sdlc/findings/ci-<scanner>.json` in the runner's copy of the app, or on the developer's machine after a local run.
- A job summary: counts per scanner and severity, the policy, and the number of blocking findings.
- Public repository: details go only to code scanning, because everybody can read the log and the artifacts (design standard §6, rule 8).
- Private repository: the summary lists the blocking findings, and the artifact `sdlc-findings` keeps the files for 14 days. Code scanning is not used there, because it needs a paid product.

## 6. Controls

| Control | Check | Job | Tool |
|---|---|---|---|
| APPSEC-020 | `ci:secrets` | Scan | Gitleaks, full history |
| APPSEC-030 | `ci:sast` | Scan | Semgrep CE, `p/default` |
| APPSEC-040 | `ci:sca` | Scan | OSV-Scanner |
| CICD-001 | `ci:workflow-security` | Scan | zizmor, actionlint |
| TEST-001 | `ci:node-quality` | Lint, types and tests | The app's own tools |

APPSEC-040 also asks for automatic updates. v0.1 does not check that; the coverage auditor still does.

## 7. Design decisions

1. **`sdlc-gate` decides what blocks.** The workflow checks out `sdlc-core` at a pinned commit and runs its gate on the findings. The assurance levels and exceptions therefore work the same in CI and in `/sdlc:gate`, and the policy exists once.
2. **All scanners share one job.** For a private repository GitHub [rounds each job up to a whole minute](https://docs.github.com/en/billing/reference/actions-runner-pricing), so five short jobs cost more than one. The scanners run side by side, so the job takes about as long as the slowest one. One green job then proves four controls; the summary shows each scanner.
3. **Only an exception accepts a risk.** Ignore comments, ignore files and scanner settings in the app are not used, because a pull request could hide its own problem with them.
4. **A failed scanner fails the job.** A missing or unreadable report is an error, never a pass. Semgrep skips test, vendor and build folders by default, so it gets a copy of the tracked files that it scans in full. A source file above 1 MB, or one that makes Semgrep time out, becomes a high finding.
5. **Scanners get as little as possible.** The app is mounted read-only, the containers have no extra privileges, and only Semgrep and OSV-Scanner have a network. The job that runs the app's own code has read access to the repository and no secrets.
6. **A missing `lint` or `test` script is an error.** A skipped check would be green and prove nothing.
7. **An exception covers one piece of code** (decision D23). For a secret, the scan reads the flagged lines from the commit that leaked them, so the same key stays one finding and another key on the same line is a new one. For a file that Semgrep did not scan, the whole file counts.

## 8. Approval points

Creating the repository, its rules and its releases: each needs the owner's yes. The workflows change nothing outside their own run.

## 9. Tests

| Test | Where | Expected result |
|---|---|---|
| Unit tests with stand-ins for Docker, npm and the gate | Every pull request | Pass on Python 3.9 and 3.13 |
| Self-test with the real scanners: a weak app that breaks every control and tries to hide it, and a clean app | Every pull request | Every control blocks; the clean app passes; an exception follows moved code and does not cover another secret |
| The workflow on this repository | Every pull request | Nothing blocks |
| The workflows called from another repository | `sdlc-reference-app`, before v0.1.0 | Done on 2026-12-28: its [first pull request](https://github.com/Secure-SDLC-Agents/sdlc-reference-app/pull/1) passes, and a [deliberately weak one](https://github.com/Secure-SDLC-Agents/sdlc-reference-app/pull/2) fails on all five controls |

## 10. Interfaces

- **`sdlc-plugin-template`** owns the SARIF converter. This repository has a copy, and CI compares it with the template's commit.
- **`sdlc-core`** owns the gate. `github-checks.md` there names the two jobs.
- **`cicd`** writes the caller workflow into apps; **`appsec`** triages the findings.

## 11. Risks and open questions

| Risk or question | Answer for now |
|---|---|
| A finding's id contained its line number, so an exception stopped matching when code moved, and it matched another secret on the same line | Fixed before v0.1.0 ([guardrails #3](https://github.com/Secure-SDLC-Agents/sdlc-guardrails/pull/3), decision D23) |
| The id contains the tool's title. A scanner that rewords its rule changes the id, and the exception must be renewed | Accepted: the finding blocks again, so nothing is hidden |
| Semgrep downloads its rules at every run, so a new rule can block an unrelated pull request | Accepted for v0.1. Pinning the rules means copying them, and their license needs a check first |
| A new vulnerability in a dependency blocks every pull request | Intended (APPSEC-040): update, or accept it with an end date |
| Semgrep can skip code that it cannot parse and still report success | The summary shows the number of warnings; they do not block |
| Test and vendored code is scanned too, so an app that commits large bundles (for example a Yarn release) needs exceptions | Accepted: a skip list would show a pull request where to hide code |
| Gitleaks reads all branches by default, so a secret on one branch blocked every pull request | Fixed: only the history of the checked-out commit counts. A secret on a branch without a pull request is not reported |
| Old secrets in the history block until each has an exception | Intended: revoke the secret, then accept the finding |
| A pull request can add an exception or lower the assurance level | The change is visible in the review. A required review of `.sdlc/` needs a second person |
