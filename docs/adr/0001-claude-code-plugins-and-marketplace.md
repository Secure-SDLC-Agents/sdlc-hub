# ADR-0001: Claude Code plugins and a marketplace for distribution and linking

- Status: Accepted, platform facts updated 2026-12-22 (see [Updated platform facts](#updated-platform-facts-2026-12-22))
- Date: 2026-12-02
- Deciders: repository owner

## Context

Every application repeats the same security, testing, CI/CD, IaC and operations practices by hand, and they drift apart (master plan §2.3). We need a way to package those practices once, version them, keep each agent in its own repository, and let any application declare which agents it uses.

## Decision

Each agent is a **Claude Code plugin** in its own GitHub repository. A hub repository, `sdlc-hub`, is a **plugin marketplace** that lists every plugin pinned to a reviewed commit. An application links to the agents through its project `.claude/settings.json`.

## Verified platform facts (Claude Code 2.1.334, official docs, 2026-12-02)

These facts shape the design. Re-check them when the `engines` range is raised.

**Plugin layout.** `.claude-plugin/plugin.json` (only `name` is required) plus components at the plugin root: `agents/`, `skills/<name>/SKILL.md`, `commands/`, `hooks/hooks.json`, `.mcp.json`, `bin/` (added to the Bash `PATH` while the plugin is enabled), `output-styles/`, `monitors/`. Useful manifest fields: `version` (pins users to that version until it changes), `engines` (Claude Code version range), `dependencies` (semver ranges), `userConfig`, `experimental.evals`.

**Environment.** Hook processes receive `CLAUDE_PLUGIN_ROOT`, `CLAUDE_PLUGIN_DATA` (persists across updates), `CLAUDE_PROJECT_DIR` and `CLAUDE_PLUGIN_OPTION_<KEY>`. These variables are **not** present in Bash-tool commands, so agents call plugin scripts through executables in `bin/`, never through `${CLAUDE_PLUGIN_ROOT}`.

**Hooks.** A command hook reads the event as JSON on stdin. A PreToolUse hook decides by printing `{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "allow|deny|ask", "permissionDecisionReason": "…"}}`. A hook entry can carry an `if` condition in permission-rule syntax, for example `"if": "Bash(git push *)"`.

**Marketplace entries.** `marketplace.json` needs `name`, `owner.name` and `plugins`. A plugin in its own repository uses `{"source": "github", "repo": "Secure-SDLC-Agents/<repo>", "ref": "<tag>", "sha": "<40-char commit>"}`; when both are set, `sha` is what gets checked out. Other source types: relative path (`./…`), `url`, `git-subdir`, `npm`, `archive`, `command`.

**Linking an application.** Project `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "sdlc-hub": {
      "source": { "source": "github", "repo": "Secure-SDLC-Agents/sdlc-hub", "ref": "<40-char commit sha>" }
    }
  },
  "enabledPlugins": {
    "sdlc@sdlc-hub": true,
    "appsec@sdlc-hub": true
  }
}
```

- A full commit SHA in `ref` is accepted from Claude Code 2.1.324 and keeps marketplace refreshes on a reviewed commit.
- Claude Code honours a repository's `extraKnownMarketplaces` **only after the folder is trusted** in the trust dialog.
- A project `enabledPlugins` entry **declares but does not install** a plugin. Each developer installs once per repository: `claude plugin install <plugin>@sdlc-hub --scope project`.
- Auto-update is off by default for third-party marketplaces, so agent upgrades are deliberate (`/sdlc:upgrade`, later).

**Tooling.** `claude plugin validate --strict <path>` validates a plugin or marketplace (use in CI). `claude plugin tag` creates `<name>--v<version>` release tags and checks that `plugin.json` and the marketplace entry agree. `claude plugin eval` runs eval cases from `evals/<case>/prompt.md` with graders in `evals/<case>/graders/*.md`. `claude --plugin-dir <path>` loads a plugin for one session without installing it.

## Phase 0 spike results (2026-12-02, Claude Code 2.1.334)

A local marketplace with one plugin (`hello-sdlc`) was linked to a scratch application through `extraKnownMarketplaces` and `enabledPlugins`. A headless run of its check command confirmed each mechanism:

| Mechanism | Result |
|---|---|
| Plugin command (`/hello-sdlc:hello`) | Loaded and ran |
| `bin/` executable on `PATH` in the Bash tool | Worked |
| Skill reading `.sdlc/profile.yaml` | Loaded on demand and summarised the profile |
| Subagent (haiku, read-only tools) | Delegated and returned its result |
| `SessionStart` hook `additionalContext` | Present in the session context |
| `PreToolUse` guard hook (`cat .env`) | Blocked the command with the guard's reason. In non-interactive runs an `ask` decision becomes a block |

A pattern-matching guard hook is defense in depth, not a sandbox. Other commands (`grep`, `sed`, a script) can still read a file the guard protects. So `sdlc-core` also writes permission deny rules for secret files into the project settings and recommends Claude Code's sandbox. The real control stays the same: no secrets in the repository.

## Updated platform facts (2026-12-22)

Learned while building `sdlc-core` v0.1, from its eval runs (2026-12-07 and 2026-12-08) and from the plugin documentation read on 2026-12-22 (Claude Code 2.1.354). Where they differ from the sections above, these are right.

- **`${CLAUDE_PLUGIN_ROOT}` works in plugin Markdown.** Claude Code replaces it with the plugin's path in the body of skills, commands and subagents. It is still not an environment variable in Bash-tool commands. So a component can name a helper's full path, `${CLAUDE_PLUGIN_ROOT}/bin/<helper>`, as a fallback.
- **`bin/` is not on `PATH` in `claude plugin eval` runs.** The bare helper name answers `command not found` there, which is why that fallback exists.
- **claude.ai and Cowork do not install a plugin that has a `bin/` folder.** Claude Code does. `claude plugin validate --strict` prints a note about it and passes.
- **Permission rules look at every part of a chained command.** `sdlc-gate …; echo $?` needs a rule for `echo` too. A heredoc never matches a prefix rule such as `Bash(sdlc-findings *)`, so helpers take their input as one argument on one line.
- **Only a person can approve a write to `.claude/settings.json`.** A run that cannot ask, such as an eval, is always refused, even when `Write` is granted. A command that writes this file must be able to hand its content to the owner instead.
- **`commands/` is the older format.** The documentation prefers `skills/` for new plugins. Both give `/<plugin>:<name>`.
- **A plugin can have an `icon`.** Claude Code ignores it; Anthropic's plugin directory shows it, and takes it only once, from the first submission.

## Alternatives considered

| Option | Why not |
|---|---|
| Copy a `.claude/` folder into every app | The drift we have today, with no versioning |
| One monorepo marketplace with all plugins | Simpler to maintain, but conflicts with the requirement that each agent can be made public on its own |
| MCP server only | No skills, hooks or subagents; weaker composition |
| Rules in CLAUDE.md only | Not enforceable, not versioned, not composable |

## Consequences

- `/sdlc:init` must write the project settings **and** give the developer the install commands, and the Phase 0 spike must prove the trust → install → use flow.
- Plugin scripts go behind `bin/` executables with plugin-prefixed names to avoid `PATH` clashes.
- Every hub release is a reviewable PR that moves a plugin's pinned `ref`/`sha`.
- The design depends on Claude Code features. Knowledge stays in Markdown and YAML so it can be reused if the platform changes (plan principle 10).
