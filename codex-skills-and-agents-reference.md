# Codex: Skills & Agents Reference

A personal cheat sheet for how to structure instructions for Codex CLI, so future-me doesn't have to relearn this.

---

## The Three Layers

| Layer | File | Scope | Loaded |
|---|---|---|---|
| Project rules | `AGENTS.md` | One project/folder | Always, every session |
| Project-local skill doc | `frontend/skills/*.md` | One project | Only when explicitly invoked or routed to from `AGENTS.md` |
| Global skill | `~/.codex/skills/<name>/SKILL.md` | Every project | Auto-discovered by Codex based on `description` match |

The mental model: **`AGENTS.md` is "always-on context." Skills are "load on demand."**

---

## 1. `AGENTS.md` — Always-Loaded Project Rules

Put short, durable rules here. It's read on every turn, so keep it lean — no long examples, no full design systems.

**Good contents:**
- Tech stack
- Folder conventions
- Build/test/typecheck commands
- UI rules that should *always* apply
- One-line routes to bigger docs: *"For X, read `path/to/skill.md`"*

**Example:**

```md
# Frontend Instructions

- Next.js App Router
- TypeScript
- Tailwind CSS
- Use lucide-react icons
- Mobile-first UI

When the user asks for frontend UI design, redesign, visual polish, layout
improvement, or production-level UI, read and follow:
`frontend/skills/frontend-ui-designer.md`
```

You can nest these: a root `AGENTS.md` for repo-wide rules, plus `frontend/AGENTS.md` for frontend-only rules.

---

## 2. Project-Local Skill Docs (`frontend/skills/*.md`)

These hold the **detailed** stuff that would bloat `AGENTS.md`: design tokens, component rules, UX states, accessibility checklists, layout rules, example patterns.

They are **not** auto-discovered — they only fire when:
- `AGENTS.md` routes to them for matching tasks, or
- You name them directly in a prompt.

So the routing line in `AGENTS.md` is what makes this work.

---

## 3. Formal Global Skills (`~/.codex/skills/<name>/SKILL.md`)

Use these for **reusable workflows you want across every project** — frontend design, Prisma debugging, API review, test-writing, etc.

**Structure:**
```text
~/.codex/skills/
  my-skill-name/
    SKILL.md              (required, exact filename)
    references/
      optional-reference.md
    scripts/
      optional-script.js
    assets/
      optional-template-file
```

**Minimal `SKILL.md`:**
```md
---
name: my-skill-name
description: Short but specific description. Include trigger words/phrases
  so Codex knows when to use this skill.
---

# My Skill Name

Use these instructions when...
```

**Why it works:** the `name` + `description` in the YAML frontmatter is what Codex scans to decide whether to auto-load the skill. Everything below the frontmatter only enters context once the skill is triggered.

**Tips:**
- Keep `description` very specific — it controls selection, vague descriptions = the skill silently never fires.
- Keep `SKILL.md` itself short.
- Push long examples/reference material into `references/`.
- Use `scripts/` for repeatable/mechanical work.
- Use `assets/` for templates/files meant to be copied into output.

---

## Decision Table: Where Does This Go?

| If it's... | Put it in... |
|---|---|
| "This is a Next.js app, use TypeScript + Tailwind" | `AGENTS.md` |
| "Run `npm run typecheck` after changes" | `AGENTS.md` |
| A one-line pointer to a bigger doc | `AGENTS.md` |
| Detailed design tokens / component rules / a11y checklist | `frontend/skills/*.md` |
| A workflow you want in *every* project, not just this one | global `~/.codex/skills/<name>/SKILL.md` |

---

## Prompting Pattern

Name the skill, the scope, and the constraint — don't just say "make it better."

**Good:**
```text
Use the project frontend UI designer skill. Redesign the login page UI only.
Make it production-quality, mobile-first, and keep backend logic unchanged.
```

**Bad:**
```text
Make it better.
```

General template:
```text
Use the project frontend UI designer skill. <Task>. Keep backend logic unchanged.
```

---

## My Current Setup (BiteDiary)

```text
biteDiary/
  AGENTS.md                          # repo-wide rules
  frontend/
    AGENTS.md                        # routes to the skill below
    skills/
      frontend-ui-designer.md        # detailed design rules (project-local)
```

Future UI prompt template:
```text
Use the project frontend UI designer skill. <Task>. Keep backend logic unchanged.
```
