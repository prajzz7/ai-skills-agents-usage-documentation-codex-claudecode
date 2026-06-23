# Claude Code: Skills, Subagents & CLAUDE.md Reference

The Claude Code equivalent of the Codex `AGENTS.md` / skills setup. Same underlying
idea, different names and folder layout.

---

## The Quick Map (vs. Codex)

| Codex concept | Claude Code equivalent |
|---|---|
| `AGENTS.md` (always-loaded project rules) | `CLAUDE.md` |
| Global `~/.codex/skills/<name>/SKILL.md` | `~/.claude/skills/<name>/SKILL.md` |
| Project-local skill doc, manually routed | `.claude/skills/<name>/SKILL.md` (project-scoped, **auto-discovered** — this is a key difference, see below) |
| (no direct equivalent) | **Subagents** — isolated workers with their own context window |

**Important difference from Codex:** in Claude Code, *both* project-level and user-level skills are auto-discovered by description matching. There's no "manual-routing-only" tier like the `frontend/skills/*.md` pattern in Codex — if you want a skill to only ever be invoked explicitly, you set `disable-model-invocation: true` in its frontmatter.

---

## 1. `CLAUDE.md` — Always-Loaded Project Context

Lives at your project root (and optionally in subfolders, e.g. `frontend/CLAUDE.md`). Loaded into every session automatically. Nested `CLAUDE.md` files **append**, they don't override the root one.

Put here:
- Project conventions, tech stack, architecture notes
- Directory structure
- Build/test/lint commands
- Recurring instructions ("never touch `src/legacy/`", "commit messages: concise, no fluff")

Generate a first draft automatically by running `/init` inside your project — Claude scans the repo and writes `CLAUDE.md` for you.

Keep it lean — same logic as `AGENTS.md` in Codex. It's read every turn, so it's a recurring token cost.

---

## 2. Skills — `SKILL.md` (Load-on-Demand Capabilities)

A skill is a **folder**, not a single file. Minimum viable skill:

```text
~/.claude/skills/test-writer/
  SKILL.md
```

Or project-scoped (shared with your team via git):
```text
.claude/skills/test-writer/
  SKILL.md
```

**`SKILL.md` anatomy:**

```md
---
name: test-writer
description: Use this skill when writing or expanding tests. Covers Vitest,
  Playwright, and house-style preferences (integration over unit, no mocks
  for the database, snapshot tests only for stable artifacts).
---

# Test writing conventions

## Framework selection
- Use Vitest for unit and integration tests.
- Use Playwright for end-to-end tests that need a browser.
- Do not introduce Jest — not configured in this repo.

## Style
- Prefer integration tests over unit tests when cost is similar.
- Do not mock the database; use the test container in `tests/setup.ts`.
```

**Optional frontmatter fields** (all optional, only `description` is recommended):
```yaml
---
name: my-skill
description: What this does and when to use it.
disable-model-invocation: true   # only invoke explicitly, never auto-load
allowed-tools: Read Grep         # restrict what tools this skill can use
---
```

**Optional supporting folders, same idea as Codex:**
```text
skill-name/
  SKILL.md          (required)
  scripts/          executable Python/Bash — output enters context, code doesn't
  references/       extra docs, loaded only when Claude actually opens them
  assets/           templates/files meant to be copied into output
```

### How discovery actually works (this is the important bit)

1. **At session start**, Claude reads only the `name` + `description` of every skill (~100 tokens each) — not the body.
2. **When your request comes in**, Claude fuzzy-matches it against those descriptions.
3. **If one matches**, the full `SKILL.md` body loads into context. If none match, nothing loads — zero cost.

This means **the `description` field is the trigger, not documentation.** A vague description = the skill silently never fires. Practical advice that's held up:

- Lead with the trigger phrase a user would actually type, then the action verb. E.g. *"Use when writing or expanding tests, running pytest, checking test coverage..."*
- Claude currently tends to **under-trigger** skills — be a little pushy in the description. Instead of "How to build a dashboard," write "...whenever the user mentions dashboards, metrics, or wants to display data, even if they don't say 'dashboard.'"
- Avoid mega-skills. One `SKILL.md` trying to cover commits + PRs + branch naming + changelogs fires less reliably than four small ones. A skill should fit on one screen.
- Write instructions as direct verbs ("Run X. Then Y. If Z, do W."), not documentation prose ("This skill is responsible for...").
- Keep the body itself concise — once loaded, it stays in context for the rest of the conversation, so every line is a recurring cost. Move long stuff to `references/`.

### Project vs. user scope

| Scope | Path | Shared with team? |
|---|---|---|
| User (you, everywhere) | `~/.claude/skills/<name>/SKILL.md` | No — personal |
| Project (this repo) | `.claude/skills/<name>/SKILL.md` | Yes, if committed to git |

### Easiest way to create one

Anthropic ships a **Skill Creator** — an interactive Q&A skill that asks about the workflow, trigger conditions, edge cases, and generates the whole folder/frontmatter for you. Worth using instead of hand-rolling the structure every time.

---

## 3. Subagents — Isolated Workers (No Codex Equivalent)

This is the one concept that doesn't map onto the Codex doc you had. A **skill changes how the main agent behaves**; a **subagent is a separate agent with its own context window** that the main session delegates a task to and gets back only the final result.

**File structure — single markdown file, not a folder:**

```text
.claude/agents/code-reviewer.md          # project-scoped
~/.claude/agents/code-reviewer.md        # user-scoped, every project
```

**Anatomy:**
```md
---
name: code-reviewer
description: Reviews a recent diff and reports issues by severity. Use
  proactively before commits touching auth, payments, or user data.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You are a security-focused code reviewer. Analyze the provided changes for:
- SQL injection, XSS, and command injection risks
- Authentication and authorization gaps
- Sensitive data in logs, errors, or responses

Return a prioritized list of findings with file/line references.
```

Key fields:
- `description` — what the main agent reads to decide whether to delegate here. Same "trigger, not doc" rule as skills applies.
- `tools` — your security lever. Omit it to inherit everything; restrict it hard for read-only roles (a reviewer shouldn't get `Write`).
- `model` — your cost lever (e.g. route a grep-heavy explorer to a cheaper model).
- The markdown body **becomes the subagent's entire system prompt**, replacing Claude Code's default one. It does *not* automatically see your `CLAUDE.md` or chat history — only what the main session hands it when delegating.

### When to reach for a subagent vs. a skill

| Use a **skill** when... | Use a **subagent** when... |
|---|---|
| You want the *main* agent to behave differently (apply conventions, follow a process) | You want a scoped task to run in its own isolated context |
| The task is lightweight / doesn't need isolation | The task is heavy-context (reading 30 files) and you don't want that polluting the main conversation |
| | You want different tool permissions than the main session has |

### Built-in subagents (no setup needed)
- **Explore** — fast, read-only codebase search. Skips `CLAUDE.md` and git status to stay cheap.
- **Plan** — research before presenting an implementation strategy. Also skips `CLAUDE.md`.
- **general-purpose** — multi-step tasks needing both exploration and edits.

### Gotchas
- Subagents are **loaded at session start** from disk. Edit the `.md` file → restart the session to pick it up. (Agents created/edited via the `/agents` command take effect immediately.)
- Project-scope overrides user-scope on a name collision.
- Subagents can't talk to each other — they only report back to the main session. If you need agents coordinating with each other, that's "agent teams," a different (heavier) feature.
- Don't overdo it: too many overlapping subagent descriptions makes auto-delegation unreliable. 4–8 well-scoped agents is plenty for most projects.

---

## Decision Table: Where Does This Go? (Claude Code)

| If it's... | Put it in... |
|---|---|
| "This is a Next.js app, use TypeScript + Tailwind" | `CLAUDE.md` |
| "Run `npm run typecheck` after changes" | `CLAUDE.md` |
| A reusable workflow (test-writing conventions, API design patterns, frontend design rules) you want auto-loaded when relevant | `.claude/skills/<name>/SKILL.md` (project) or `~/.claude/skills/<name>/SKILL.md` (user) |
| A scoped task you want run in an isolated context with its own tool permissions (security review, dependency audit) | `.claude/agents/<name>.md` or `~/.claude/agents/<name>.md` |
| Detailed reference material too long for the skill body | `references/` inside the skill folder |

---

## Minimal Setup to Copy

```text
my-project/
  CLAUDE.md                          # always-loaded project rules
  .claude/
    skills/
      frontend-ui-designer/
        SKILL.md                     # auto-loads on UI redesign requests
    agents/
      code-reviewer.md               # delegate-on-demand, isolated context
```

**Prompting pattern**, same spirit as Codex:
```text
Use the frontend-ui-designer skill. Redesign the login page UI only.
Production-quality, mobile-first, keep backend logic unchanged.
```

To explicitly invoke rather than rely on auto-trigger, you can also just name it:
```text
Have the code-reviewer subagent look at my latest commit.
```
