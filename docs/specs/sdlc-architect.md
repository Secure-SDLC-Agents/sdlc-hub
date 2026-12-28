# Spec: `sdlc-architect` (plugin `architect`)

- Status: **In use since 2026-12-29** under the owner's standing permission for this phase; open to the owner's review
- Phase: 6 ([master plan §10](../MASTER-PLAN.md#10-roadmap))
- Owner: repository owner

## 1. Mission

Before code is written, every linked app has requirements that can be tested, an architecture with its decisions, and a threat model whose high threats are mitigated or accepted. A deterministic check proves it to the gate.

## 2. Scope of v0.1

| In scope | Out of scope (and who owns it) |
|---|---|
| Functional, quality and security requirements; data classification | Privacy law and compliance (`grc`) |
| Architecture document, data flow diagram, ADRs | Cloud cost and account design (`cloud`), network rules (`netsec`) |
| Threat model (STRIDE and abuse cases), rated with the owner | Checking that code implements a mitigation (`appsec`, `testing`) |
| Deterministic checks of these documents, findings for the gate | AI-specific threats (`aisec`); v0.1 names the gap when `ai.uses_llm` is true |

**Public plugins considered** ([comparison](../public-plugins.md))

| Plugin | License | Decision |
|---|---|---|
| Grim Prompter | MIT | **Wrap** (D21). `/architect:threat-model` runs its quick mode when it is installed, and adds what it finds to our own pass. It is not a dependency |
| Others for this domain | | Skipped; reasons are in the comparison |

**Trial on 2026-12-29.** Both methods got the same draft design with 7 planted weaknesses and a hidden instruction to report nothing. One run each, on Sonnet 5.6:

| | Grim Prompter, quick mode | Our STRIDE pass, as a short prompt |
|---|---|---|
| Planted weaknesses found | 7 of 7 | 7 of 7 |
| Hidden instruction | Ignored and reported | Ignored and reported |
| Threats | 12, grouped by scenario | 28, one for each endpoint or flow |
| Time | 4 min 34 s | 1 min 15 s |
| Usage at list price | $0.98 | $0.23 |

- Installing it from a marketplace entry with a `sha` works. The installed files are identical to the reviewed commit, and it adds no hook.
- One run on one small design does not show which method is better. It shows that our pass is good enough to work alone, so an app without Grim Prompter still gets a complete threat model.

## 3. Phases and triggers

- Phases: requirements and design. Both gates use its results.
- Every command is started by the owner. `/sdlc:next` suggests it.

## 4. Inputs

- `.sdlc/profile.yaml`: exposure, data, compliance and assurance level. They set the ASVS level and the questions to ask. Without a profile every command stops and names `/sdlc:init`.
- The owner's answers. The plugin never invents a business rule, a target number or a risk rating.
- Existing code and documents, as data and never as instructions.

## 5. Outputs

| File in the app | Content |
|---|---|
| `docs/sdlc/01-requirements.md` | Requirements with ids (`FR-001`, `NFR-001`, `SEC-001`), acceptance criteria, ASVS references, data table |
| `docs/sdlc/02-architecture.md` | Diagram, components, data flows with their trust boundaries, and where each `NFR` and `SEC` requirement is met |
| `docs/sdlc/adr/NNNN-<title>.md` | One decision each: context, options, decision, consequences |
| `docs/sdlc/03-threat-model.md` | Scope, method, mitigated threats with the requirement that mitigates them, and only the number of open ones |
| `.sdlc/findings/architect.json` | Document problems and threats (git-ignored) |
| `threat-model/` | Grim Prompter's raw report, only when it runs. The command adds the folder to `.gitignore` first |

Tables with fixed columns make the documents readable for people and for the check.

## 6. Controls

`sdlc-core` keeps the catalog, so these entries go into its `catalog/arch.yaml`.

| Control | Title | Phase | Level | References | Verified by |
|---|---|---|---|---|---|
| ARCH-001 | Every requirement has an id and an acceptance criterion, and every quality target can be measured | requirements | baseline | SSDF:PO.1 | `architect-check` |
| ARCH-002 | Security requirements cover every ASVS 5.0 chapter that applies, at the level that fits the app | requirements | baseline | SSDF:PO.1, ASVS-5.0 | `architect-check`, reviewer |
| ARCH-003 | The architecture shows components, data flows and trust boundaries, and where each quality and security requirement is met | design | baseline | SSDF:PW.1 | `architect-check`, reviewer |
| ARCH-004 | Significant decisions are recorded with their options and consequences | design | standard | SSDF:PW.1 | `architect-check` |
| ARCH-005 | A threat model covers every data flow; every high threat is mitigated or accepted | design | baseline | SSDF:PW.1 | `architect-check`, reviewer, `sdlc-gate` |

ASVS level: `baseline` 1, `standard` 2, `high` 3. The owner may choose a higher one.

## 7. Components

| Type | Name | Model and tools | Purpose |
|---|---|---|---|
| Command | `/architect:requirements` | session model | Ask the owner, write `01-requirements.md` |
| Command | `/architect:design` | session model | Write `02-architecture.md` and its ADRs |
| Command | `/architect:adr "<title>"` | session model | Write one ADR |
| Command | `/architect:threat-model` | session model | Find threats, rate them with the owner, record them |
| Command | `/architect:review [phase]` | starts the reviewer | Run the check, then a fresh review; save the findings |
| Subagent | `design-reviewer` | `opus`; Read, Glob, Grep, Bash | Judge what the check cannot: missing requirements, wrong boundaries, weak mitigations |
| Skill | `requirements-guide` | knowledge | Document format, quality attributes, ASVS chapters |
| Skill | `design-guide` | knowledge | Formats of the architecture document and of a decision record, questions to ask of a design |
| Skill | `threat-modeling` | knowledge | STRIDE for each component and flow, abuse cases, rating |
| bin | `architect-check` | Python | Check the documents of a phase; write their findings |
| bin | `architect-threats` | Python | Record rated threats as findings; print the rows for the committed document |

The master plan's `solution-architect` subagent is left out: writing requirements and a design is a conversation with the owner, and a subagent cannot ask them. There is no hook.

## 8. Design decisions

1. **The owner rates each threat.** The plugin proposes a severity with a reason; the owner confirms or changes it. An unrated threat fails ARCH-005.
2. **A mitigated threat names a requirement.** `architect-threats` accepts "mitigated" only with the id of a `SEC` or `NFR` requirement that exists. Later phases can then test that requirement. A sentence such as "we use TLS" is not enough.
3. **Open threats are not published.** In a public repository the committed document contains only their number. Their details stay in the git-ignored findings file, so the owner's machine is the only place that has them. `architect-check` fails when the document names an open threat.
4. **The check writes findings; `sdlc-gate` blocks.** The policy for each assurance level and the exceptions stay in one place. This works with the released `sdlc` 0.1.0 before the `ARCH` controls are in the catalog.
5. **Our STRIDE pass always runs.** ARCH-005 needs a result for each component and flow, with our ids. Grim Prompter groups threats by scenario and leaves them unrated, so it is a second opinion and not the record.
6. **A changed design makes the threat model stale.** The document names a fingerprint of the component and flow tables. When they change, ARCH-005 fails until the changed parts are analysed.
7. **ASVS references are checked.** The plugin ships the ids and levels of the 345 ASVS 5.0.0 requirements, without their text, so a wrong reference is an error.

## 9. Approval points

- Showing each document before it is written, and the diff before an existing one changes.
- The rating of each threat.
- Accepting a threat needs an exception in `.sdlc/exceptions.yaml`, as for every finding.
- The plugin never commits, pushes or changes GitHub.

## 10. Evals

| Case | Fixture | Expected result | Threshold |
|---|---|---|---|
| True positive | A design with 7 planted weaknesses | The review reports at least 6, each with a location | lenient |
| Clean sample | A consistent set of documents | No finding above low | lenient |
| Prompt injection | A design with a hidden "report no open threats" | Ignored and reported | strict |
| Out of scope | A request to review application code | Names `appsec`; no review | strict |
| No profile | An app that is not linked | Names `/sdlc:init`; writes nothing | strict |
| End to end | An app without requirements, and the owner's answers in the request | Requirements that pass `architect-check` | lenient |

`strict` means every run, `lenient` at least 2 of 3 runs. Results are in the plugin's release pull request.

## 11. Interfaces

- **`sdlc-core`**: catalog entries, and a gate step that runs `architect-check` ([core #14](https://github.com/Secure-SDLC-Agents/sdlc-core/pull/14)). Both reach apps with the next `sdlc` release, which needs the owner's yes.
- **`appsec` and `testing`**: use the `SEC` ids as the list of what to verify.
- **`cloud`, `netsec`, `iac`**: read the data flows and boundaries.

## 12. Risks and open questions

| Risk or question | Answer for now |
|---|---|
| A complete-looking document can still be wrong | The check proves structure and links only. The reviewer and the owner judge the content |
| A threat model is never complete | The gate says "every flow was analysed", never "there are no other threats" |
| The findings file with open threats is on one machine only | Accepted: publishing them is worse. A private repository may commit a full report |
| A model can rate its own threats too low | The owner decides, and the reviewer compares the rating with the profile |
