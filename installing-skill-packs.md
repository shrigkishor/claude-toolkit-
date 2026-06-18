# Installing skill packs in a project

A developer guide for adding shared **skill packs** to a repo so every teammate gets the
same agent workflows on clone. This repo already vendors [Matt Pocock's
skills](https://github.com/mattpocock/skills); this doc explains how that was done and how to
add [Addy Osmani's agent-skills](https://github.com/addyosmani/agent-skills) **alongside** them
using the same mechanism.

> Audience: developers setting up or extending the agentic tooling for this project.
> For _which skill to use when_, see [`skills-playbook.md`](./skills-playbook.md). For the
> mechanics of authoring a house skill, see [`../../.claude/skills/README.md`](../../.claude/skills/README.md).

---

## 1. The two packs

| Pack | Repo | Flavour | Naming |
| --- | --- | --- | --- |
| **Matt Pocock's skills** | `mattpocock/skills` | Small, composable, "real engineering" procedures — grilling, TDD, diagnosis, issue/PRD creation, triage. Already installed here. | `tdd`, `diagnose`, `to-issues`, `to-prd`, `triage`, `grill-with-docs`, `grill-me`, `zoom-out`, `handoff`, `review`, `improve-codebase-architecture`, `git-guardrails-claude-code` |
| **Addy Osmani's agent-skills** | `addyosmani/agent-skills` | 23 lifecycle skills + 7 slash commands mapping the full dev lifecycle (spec → plan → build → test → review → ship), with anti-rationalization and verification gates baked in. | `spec-driven-development`, `planning-and-task-breakdown`, `incremental-implementation`, `test-driven-development`, `api-and-interface-design`, `frontend-ui-engineering`, `code-review-and-quality`, `security-and-hardening`, `performance-optimization`, `git-workflow-and-versioning`, … |

Both are MIT-licensed, both are plain `SKILL.md` Markdown, and both are designed to be vendored
into a repo and committed so the whole team shares them.

---

## 2. How this repo installs skills: `skills.sh` + a lockfile

This project uses the **[skills.sh](https://skills.sh)** installer (`npx skills`). It clones a
source repo, copies the `SKILL.md` directories you select into your agent folders
(`.claude/skills/` for Claude Code, `.agents/skills/` for AGENTS.md-based agents, etc.), and
records each one in **`skills-lock.json`** at the repo root:

```jsonc
{
  "version": 1,
  "skills": {
    "tdd": {
      "source": "mattpocock/skills",
      "sourceType": "github",
      "skillPath": "skills/engineering/tdd/SKILL.md",
      "computedHash": "15a7b5e3…"   // detects upstream drift / local tampering
    }
    // …
  }
}
```

The lockfile is the source of truth for what's vendored and from where. Because the installer is
**source-agnostic** (any GitHub repo with a `skills/` tree), the same tool installs Addy's pack —
so both packs land in one `.claude/skills/` directory tracked by one `skills-lock.json`. That is
the recommended path: one mechanism, one update command, one review surface.

---

## 3. Reference: Matt Pocock's skills (already done here)

Recorded so you can reproduce the setup on a fresh repo. **You do not need to re-run this here.**

```bash
# 1. Run the installer (interactive)
npx skills@latest add mattpocock/skills

# 2. In the picker: select the skills you want and the agents to install them on
#    (Claude Code, Codex, …). IMPORTANT: also select `setup-matt-pocock-skills`.

# 3. Configure the pack for this repo — run inside your agent:
/setup-matt-pocock-skills
#    Asks: which issue tracker (GitHub / GitLab / Linear / local files),
#           which triage labels, where domain docs live.
#    Writes docs/agents/{issue-tracker,triage-labels,domain}.md + the
#           `## Agent skills` block in CLAUDE.md.
```

The per-repo answers for this project already live in
[`issue-tracker.md`](./issue-tracker.md), [`triage-labels.md`](./triage-labels.md), and
[`domain.md`](./domain.md). Re-run `/setup-matt-pocock-skills` only to switch trackers or start over.

---

## 4. Adding Addy Osmani's agent-skills per project

Two routes. **Route A keeps everything consistent with this repo and is recommended.**

### Route A — `skills.sh` (recommended: matches the existing setup)

From the repo root, in your normal terminal (not inside the agent):

```bash
npx skills@latest add addyosmani/agent-skills
```

In the interactive picker:

- Select the lifecycle skills you want (or all of them).
- Select the same agent target(s) you used for Matt's pack (Claude Code → `.claude/skills/`).

The installer vendors the chosen `SKILL.md` directories into `.claude/skills/` and appends them
to `skills-lock.json` with `"source": "addyosmani/agent-skills"`. Then commit:

```bash
git add .claude/skills .agents/skills skills-lock.json
git commit -m "Add addyosmani/agent-skills via skills.sh"
git push
```

Teammates get both packs on their next pull — no per-developer install step.

> **Slash commands note.** Addy's 7 commands (`/spec`, `/plan`, `/build`, `/test`, `/review`,
> `/code-simplify`, `/ship`) live in his repo's `.claude/commands/`. `skills.sh` installs the
> **skills**, not the commands. If you want the commands too, copy them in (see Route B step) or
> just invoke the underlying skills by name — the model auto-invokes them by context regardless.

### Route B — Claude Code plugin marketplace (Addy's native path)

Addy's repo is also a Claude Code plugin. This installs the skills **and** the slash commands, but
it lives outside `skills-lock.json`, so it's a separate update/review surface from Matt's pack.

Project-scoped, committed to the repo — add to `.claude/settings.json`:

```jsonc
{
  "extraKnownMarketplaces": {
    "addy-agent-skills": {
      "source": { "source": "github", "repo": "addyosmani/agent-skills" }
    }
  },
  "enabledPlugins": {
    "agent-skills@addy-agent-skills": true
  }
}
```

Commit it; when a teammate opens the repo in Claude Code and trusts the folder, they're prompted to
install. Plugin skills/commands are **namespaced** (`/agent-skills:spec`). If clone fails over SSH,
add the marketplace once over HTTPS:
`/plugin marketplace add https://github.com/addyosmani/agent-skills.git`.

> Don't use Route A **and** Route B for the same pack, or you'll get the skills twice (once vendored,
> once via the plugin).

---

## 5. Running both packs on the same project

The packs coexist cleanly — skill **names don't collide** (file paths differ), so nothing
overwrites. What you do get is **functional overlap**: two skills that do similar things under
different names. Decide a house default for each overlap so the team isn't guessing.

| Concern | Matt Pocock | Addy Osmani | Suggested default for this repo |
| --- | --- | --- | --- |
| Test-first dev | `/tdd` | `test-driven-development` | `/tdd` — it's already wired into the playbook and the BUILD phase. |
| Diff / code review | `/review` (⚠️ in-progress) + `@reviewer` subagent | `code-review-and-quality` | Keep `@reviewer` as the stable reviewer; treat the others as supplementary checklists. |
| Issues / PRD | `/to-issues`, `/to-prd` (→ Jira `FIS`) | `planning-and-task-breakdown`, `spec-driven-development` | `/to-issues` + `/to-prd` — they're configured for our Jira tracker; Addy's are tracker-agnostic. |
| Plan pressure-testing | `/grill-with-docs`, `/grill-me` | `spec-driven-development`, `idea-refine` | `/grill-with-docs` — it also writes our `CONTEXT.md` / ADRs. |
| Architecture health | `/improve-codebase-architecture` | (n/a) | Matt's. |
| Security / perf / frontend / API design | (n/a) | `security-and-hardening`, `performance-optimization`, `frontend-ui-engineering`, `api-and-interface-design` | Addy's — these fill gaps Matt's pack doesn't cover. |

**Rule of thumb:** Matt's pack owns the **process spine** already documented in the
[playbook](./skills-playbook.md) (shape → slice → build → review → ship → maintain, tied to our
Jira + domain docs). Addy's pack is **additive depth** for areas the playbook is thin on — security
hardening, performance, frontend/UI, API contracts. When two skills overlap, prefer the one in the
playbook so behaviour stays predictable and tracker/doc integrations keep working.

After adding Addy's pack, update [`skills-playbook.md`](./skills-playbook.md) to slot the new skills
into the relevant phases and note the chosen default for each overlap above. The playbook, not the
raw skill list, is what developers actually read.

---

## 6. Verify, update, and maintain

**Verify the install** — open the repo in Claude Code and run `/help`; both packs' skills/commands
should appear. Model-invoked skills (e.g. `security-and-hardening`) fire by context — no command
needed. Or ask the agent to list its available skills.

**Spot-check the lockfile** is consistent with disk:

```bash
ls .claude/skills                 # vendored skill dirs
cat skills-lock.json | jq '.skills | keys'   # what the lockfile thinks is installed
```

**Update** to pick up upstream changes (re-run the installer; it refreshes vendored copies and the
`computedHash`):

```bash
npx skills@latest add mattpocock/skills
npx skills@latest add addyosmani/agent-skills
git add .claude/skills .agents/skills skills-lock.json && git commit -m "Update skill packs"
```

A changed `computedHash` in a diff means a skill's content changed since last install — review it
like any other code change before merging.

**Sharing is automatic:** because `.claude/skills/` and `skills-lock.json` are committed (the repo's
`.gitignore` only excludes `*.local.json` overrides), every developer gets both packs on clone. No
desktop-app or per-user setup is required for the vendored (Route A) install.

---

## TL;DR

1. Matt's pack is already vendored here via `skills.sh` and configured through `/setup-matt-pocock-skills`.
2. Add Addy's the same way: `npx skills@latest add addyosmani/agent-skills`, pick Claude Code, commit `.claude/skills` + `skills-lock.json`.
3. They coexist — names don't clash. For overlapping skills, default to the one in the
   [playbook](./skills-playbook.md), and use Addy's pack for the gaps (security, perf, frontend, API design).
4. Then update the playbook so the team knows the new skills exist and which to reach for.
