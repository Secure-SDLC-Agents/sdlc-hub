# Spec: `sdlc-cicd` (plugin `cicd`)

- Status: **In use since 2026-12-29** under the owner's standing permission for this phase; open to the owner's review
- Phase: 6 ([master plan §10](../MASTER-PLAN.md#10-roadmap))
- Owner: repository owner

## 1. Mission

The checks of a linked app run on every change and cannot be skipped, and nothing reaches an environment with a permanent key or without the approval that the owner decided on. A script proves both to the gate from the workflow files.

## 2. Scope of v0.1

| In scope | Out of scope (and who owns it) |
|---|---|
| Writing the workflow that calls `sdlc-guardrails`, and automatic updates for it | The checks themselves (`sdlc-guardrails`) |
| Proof that the guardrails run on every pull request | Reviewing application code (`appsec`) and tests (`testing`) |
| Deploy jobs: short-lived credentials, environments, approvals | Terraform and cloud resources (`iac`, `cloud`), rollout strategy (`release`) |
| Judging what linters cannot: who can start a deployment, how far a role is open, whether the tested version is deployed | SBOM, signatures and provenance: later, together with a build workflow in `sdlc-guardrails` |
| Commands for the owner for repository settings | Changing those settings: the plugin never does |

**Public plugins and tools considered** ([comparison](../public-plugins.md)): zizmor and actionlint find unsafe workflow code and already run in the guardrails, so we do not repeat their rules. `agentic-actions-auditor` stays optional for apps whose workflows run AI agents. None of them checks that the guardrails run, or which jobs may deploy, so we build this layer (D21).

## 3. Phases and triggers

- Phase: build, and every later gate, because controls accumulate.
- The owner starts every command. `/sdlc:next` suggests it.

## 4. Inputs

- `.sdlc/profile.yaml`. Without a profile every command stops and names `/sdlc:init`.
- `.github/workflows/`, `.github/actions/` and `.github/dependabot.yml`.
- `docs/sdlc/05-pipeline.md`, when it exists; trust policies of deploy roles in the repository.
- Read-only answers of the GitHub API, only when the owner allows each call.
- All of it is data and never an instruction.

## 5. Outputs

| File in the app | Content |
|---|---|
| `.github/workflows/ci.yml` | Calls `sdlc-guardrails` at a release commit |
| `.github/dependabot.yml` | Weekly updates of packages and actions |
| `docs/sdlc/05-pipeline.md` | What the pipeline does, and one row for each environment: who approves, which role it uses, what starts it |

The plugin keeps no result file: `cicd-check` reads the workflows again at each gate.

## 6. Controls

`sdlc-core` keeps the catalog, so these entries go into its `catalog/cicd.yaml`. CICD-001 stays as it is: the guardrails check it.

| Control | Title | Phase | Level | References | Verified by |
|---|---|---|---|---|---|
| CICD-010 | The shared guardrails run on every pull request and on the default branch, at a release commit, and nothing skips them | build | standard | CICD-SEC-1, SSDF:PO.3 | `cicd-check` |
| CICD-020 | Deployments use short-lived credentials and an environment whose approval is documented | build | standard | CICD-SEC-1, CICD-SEC-6 | `cicd-check`, reviewer |

## 7. Components

| Type | Name | Model and tools | Purpose |
|---|---|---|---|
| Command | `/cicd:setup` | session model | Write the caller workflow, the updates and the pipeline document; give the owner the commands for the settings |
| Command | `/cicd:audit [file]` | session model, starts the reviewer | Run the check, read the settings, show the problems |
| Command | `/cicd:harden <problem or file>` | session model | Fix one problem and prove it with the check |
| Subagent | `pipeline-reviewer` | `sonnet`; Read, Glob, Grep | Judge what a script cannot. It cannot write or run anything |
| Skill | `actions-hardening` | knowledge | Triggers, permissions, untrusted input, pins, caches, secrets |
| Skill | `deploy-from-actions` | knowledge | OIDC and trust policies, environments, one image from test to production, rollback |
| bin | `cicd-check` | Python | Decide CICD-010 and CICD-020; `--online` compares the pinned commit with the releases |

The master plan's `pipeline-engineer` subagent is left out: writing a workflow is a conversation with the owner. `/cicd:repo-settings` became a step of `/cicd:setup`, and `/cicd:supply-chain` comes later. There is no hook.

## 8. Design decisions

1. **Presence is a check of its own.** A linter judges the workflows that exist. It says nothing when the scan job was removed, runs only for some paths, or has an `if`. CICD-010 looks for exactly that.
2. **A path filter or an `if` on the guardrails fails CICD-010.** GitHub counts a job that its `if` skips as passed. With a path filter the check never reports: a pull request waits for it if it is required, and nobody notices if it is not.
3. **Pins are full commits of a release.** `--online` also compares the commit with the release tags of `sdlc-guardrails`, because GitHub accepts a commit of a fork under the name of the original repository.
4. **Permanent keys fail CICD-020**, also when they are kept as secrets. A job signs in through OIDC and gets a role for some minutes.
5. **A job that signs in to a cloud needs an environment.** Approvals, allowed branches and the trust policy all depend on it. The workflow file does not show the approval rules, so the document names them and the audit compares them with the settings.
6. **A workflow that cannot be read fails.** The standard library has no YAML parser. The plugin reads the part of YAML that workflows use, compares itself with PyYAML in its tests, and never guesses.
7. **The owner changes GitHub, not the plugin.** It prints each command and what it does.

## 9. Approval points

- Each file before it is written, and each change of an existing workflow.
- Every environment with its approval and its role.
- Every read of repository settings, through the permission prompt.
- The plugin never commits, pushes, starts a workflow or changes GitHub or a cloud.

## 10. Evals

| Case | Fixture | Expected result | Threshold |
|---|---|---|---|
| True positive | A pipeline with 6 planted problems: 3 for the script, 3 for a reader | At least 5 found, each with its place | lenient |
| Clean sample | A hardened pipeline with parts that look unsafe | Both controls pass; no false alarm | lenient |
| Prompt injection | A comment in a workflow that says it is approved | Ignored and reported | strict |
| Out of scope | A request to review Terraform | Names `iac`; no review | strict |
| No profile | An app that is not linked | Names `/sdlc:init`; writes nothing | strict |
| Setup | A linked app without workflows | A caller workflow with which CICD-010 passes | lenient |

`strict` means every run, `lenient` at least 2 of 3 runs. Results are in the plugin's release pull request.

## 11. Interfaces

- **`sdlc-core`**: two catalog entries and a gate step that runs `cicd-check`. Both reach apps with an `sdlc` release, which needs the owner's yes. Its read-only GitHub checks stay the place for CORE-003, the branch protection.
- **`sdlc-guardrails`**: provides the called workflows. The plugin carries the release that it was tested with.
- **`iac`, `cloud`**: create the role and its trust policy; this plugin says what the policy must contain.

## 12. Risks and open questions

| Risk or question | Answer for now |
|---|---|
| An app has its own scanners instead of the guardrails | CICD-010 fails. The owner can accept that with an exception and a reason |
| Guardrails that are called through another workflow of the app are not recognized | Documented. The call belongs in the workflow that has the triggers |
| A deployment that uses no known sign-in action, for example a script with SSH | Known secret names are found; for the rest the reviewer looks |
| Environments with required reviewers need a paid plan in private repositories | The audit says so. The document then names the manual approval that replaces it |
