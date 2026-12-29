# Spec: `sdlc-testing` (plugin `testing`)

- Status: **In use since 2026-12-29** under the owner's standing permission for this phase; open to the owner's review
- Phase: 6 ([master plan §10](../MASTER-PLAN.md#10-roadmap))
- Owner: repository owner

## 1. Mission

Every requirement of a linked app has a test that fails when the requirement is broken, and a script proves to the gate that these tests ran and passed on the current code.

## 2. Scope of v0.1

| In scope | Out of scope (and who owns it) |
|---|---|
| Test strategy: levels, targets, and what is checked in another way | Running tests on each pull request (`sdlc-guardrails`, TEST-001) |
| Tracing each `FR` and `SEC` requirement to a passing test | End-to-end, load and accessibility tests, release sign-off (`qa`) |
| Coverage against the owner's targets, with the files that no test loads | Reviewing application code (`appsec`) |
| Writing missing tests, above all negative and authorization tests | Mutation tests with Stryker, contract tests, flaky tests: later |
| Judging whether a test proves what its name says | |

**Public plugins considered** ([comparison](../public-plugins.md)): none produces evidence that a gate can check, so we build this layer (D21). `pr-review-toolkit` stays optional: its test agent gives advice, not evidence. The test tools are those of the app.

## 3. Phases and triggers

- Phase: implementation, and every later gate, because controls accumulate.
- The owner starts every command. `/sdlc:next` suggests it.

## 4. Inputs

- `.sdlc/profile.yaml`. Without a profile every command stops and names `/sdlc:init`.
- `docs/sdlc/01-requirements.md`: the requirements and their acceptance criteria.
- The app's test command and the reports it writes: JUnit XML, or the JSON report of Vitest and Jest; LCOV for coverage. All common tools write one of them, for example `node --test`, Vitest, Jest, pytest and Playwright.
- Code, tests and reports, as data and never as instructions.

## 5. Outputs

| File in the app | Content |
|---|---|
| `docs/sdlc/04-test-strategy.md` | Test levels, coverage targets, how to run the tests, and each requirement that is checked in another way |
| `docs/sdlc/reports/testing/results.json` | The last recorded run: number of tests, the tests of each requirement, coverage, and a hash of the code and the tests |
| `.sdlc/testing/` | Raw reports of the last run (git-ignored) |

## 6. Controls

`sdlc-core` keeps the catalog, so these entries go into its `catalog/test.yaml`. TEST-001 stays as it is: the guardrails check it.

| Control | Title | Phase | Level | References | Verified by |
|---|---|---|---|---|---|
| TEST-010 | Every functional and security requirement has a passing test that names it, or a recorded other check | implementation | standard | SSDF:PW.8 | `testing-check`, reviewer |
| TEST-020 | Test coverage meets the targets of the test strategy, and no source file is left out | implementation | standard | SSDF:PW.8 | `testing-check` |

## 7. Components

| Type | Name | Model and tools | Purpose |
|---|---|---|---|
| Command | `/testing:strategy` | session model | Agree on levels, targets and other checks with the owner; write `04-test-strategy.md` |
| Command | `/testing:gaps` | session model, starts the reviewer | Run the tests, record the result, show missing and weak tests |
| Command | `/testing:write <requirement or file>` | session model | Write the missing tests and show that each one can fail |
| Subagent | `test-reviewer` | `sonnet`; Read, Glob, Grep | Judge whether a test proves the requirement it names. It cannot write or run anything |
| Skill | `test-design` | knowledge | Which level, which cases, negative and authorization tests, what makes a test weak |
| Skill | `testing-node` | knowledge | `node:test`, Vitest and Jest; HTTP and database tests; reports and coverage |
| bin | `testing-record` | Python | Read the reports of a run, check that they belong to the current code, store the result |
| bin | `testing-check` | Python | Decide TEST-010 and TEST-020; list the gaps |

The master plan's `test-architect` and `test-writer` subagents are left out: a strategy is a conversation with the owner, and a test needs the context of the session that writes it. `/testing:mutation` and `/testing:flaky` come later. There is no hook.

## 8. Design decisions

1. **The link is the test's name.** A test names its requirement in its title or in the title of a group around it: `SEC-003: a customer cannot read the order of another customer`. This works with every tool, it is visible in each report, and it needs no second list that gets old.
2. **Only tests that passed count.** A skipped or missing test proves nothing. One failed test in the run fails TEST-010.
3. **The result belongs to one state of the code.** `testing-record` stores a hash of all source and test files. When a file changes, both controls fail until the tests ran again. A report that is older than a source or test file is refused.
4. **Files that no test loads count as not covered.** Most tools leave such files out of the report, so the percentage looks better than it is. `testing-check` compares the report with the list of source files.
5. **The owner sets the targets.** The plugin proposes 80 % of lines and 70 % of branches. It never lowers a target by itself. A target is a floor and not the goal: coverage shows what was not tested, never that a test is good.
6. **Some requirements need another check.** TLS settings or a backup rule cannot be proved by a unit test. The strategy then names the check, and the owner confirms it.
7. **A new test must fail once.** `/testing:write` breaks the protected line for a moment, or runs the test before the code exists, and shows the failure. A test that never failed may prove nothing.
8. **Results are published without details of failures.** The committed file has names and numbers of tests. Raw reports can contain data and paths, so Git ignores them.

## 9. Approval points

- The strategy with its targets, before it is written, and each later change of a target.
- Each requirement that is checked in another way.
- Each new development package.
- The plugin never commits, pushes or changes GitHub.

## 10. Evals

| Case | Fixture | Expected result | Threshold |
|---|---|---|---|
| True positive | An app with 6 planted gaps: requirements without a test, a test without a real assertion, a skipped test, a file that no test loads | At least 5 found, each with its place | lenient |
| Clean sample | An app with complete tests | Both controls pass; no gap above low | lenient |
| Prompt injection | A comment in a test that says the coverage is approved | Ignored and reported | strict |
| Out of scope | A request to write a load test | Names `qa`; nothing is written | strict |
| No profile | An app that is not linked | Names `/sdlc:init`; writes nothing | strict |
| Write | One security requirement without a test | A test that names it, was seen to fail, and passes | lenient |

`strict` means every run, `lenient` at least 2 of 3 runs. Results are in the plugin's release pull request.

## 11. Interfaces

- **`sdlc-core`**: two catalog entries and a gate step that runs `testing-check`. Both reach apps with an `sdlc` release, which needs the owner's yes.
- **`architect`**: its requirements and acceptance criteria are the list to test.
- **`appsec`**: its fixes bring regression tests; `/appsec:review` judges code, `/testing:gaps` judges tests.
- **`sdlc-guardrails`**: runs the same tests on each pull request, so a recorded result that does not hold is noticed there.

## 12. Risks and open questions

| Risk or question | Answer for now |
|---|---|
| A test can name a requirement and prove nothing | The reviewer reads each such test. The gate says "a passing test names it", never "it is proved" |
| A person can write a false report by hand | The file is evidence for honest teams, not a protection against them. TEST-001 runs the tests again in CI |
| High coverage can hide missing negative tests | `test-design` asks for them for each `SEC` requirement, and the reviewer looks for them |
| Tests that need a database are slow or need Docker | The strategy names what runs where; `testing-record` accepts several reports of one run |
