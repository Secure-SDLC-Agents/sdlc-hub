# Spec: `sdlc-<domain>` (plugin `<name>`)

- Status: Draft | Approved (date, approver)
- Wave / phase: see master plan §10
- Owner: repository owner

## 1. Mission
One or two sentences: what this agent makes true for every linked app.

## 2. Scope
| In scope | Out of scope (and who owns it) |
|---|---|
| | |

**Public plugins considered** (plan §5.3)

| Plugin | License | Use, wrap or skip, and why |
|---|---|---|
| | | |

## 3. SDLC phases and triggers
- Phases where it runs:
- Auto-delegation triggers (files, events):
- Commands that invoke it:
- Gate(s) it contributes to:

## 4. Inputs
- Profile fields it reads, and how they change its behaviour:
- Files and docs it reads:
- Tools and their minimum versions:

## 5. Outputs and artifacts
- Files written in the app (paths):
- Findings (`.sdlc/findings/<plugin>.json`):
- Reports (`docs/sdlc/reports/<plugin>/…`):

## 6. Controls and standards
| Control ID | Title | Level | applies_when | Standard refs | Verified by | Enforced in |
|---|---|---|---|---|---|---|
| | | | | | | |

## 7. Components
| Type | Name | Model / tools | Purpose |
|---|---|---|---|
| Subagent | | | |
| Skill | | | |
| Slash command (skill) | | | |
| Hook | | | |
| bin | | | |

## 8. Approval points
Every action that needs the owner's explicit approval.

## 9. Evals
| Case | Fixture | Expected result | Threshold |
|---|---|---|---|
| True positive | | | |
| Clean sample | | | |
| Prompt injection | | | |
| Out of scope | | | |
| No profile | | | |

## 10. Interfaces with other agents
Hand-offs in and out, and shared files.

## 11. Risks and open questions
