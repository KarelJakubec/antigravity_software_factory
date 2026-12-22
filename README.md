# Antigravity Software Factory

A lightweight, spec-driven **multi-project software factory** plugin for [Google Antigravity](https://antigravity.google). It pairs **GitHub Issues** and the **[Elephant-Goldfish Model (EGM)](https://github.com/google/elephant-goldfish-model)** with isolated Git worktrees, per-project verification gates (`AGENTS.md`), and a zero-context **Code Goldfish** diff auditor.

Built for solo developers and lean teams managing multiple distinct codebases at **\$0 extra infrastructure cost**: install the factory once globally, then calibrate each repository in minutes.

---

## Architecture: One Global Factory, Many Project Instances

Long, single-thread AI coding chats suffer from **context pollution** and **self-grading bias**: the same agent that brainstorms a feature or writes code will rationalize its own blind spots.

This plugin enforces clean context boundaries across the entire lifecycle:

```text
1. INTAKE (GitHub Issues)      2. DESIGN GATE (EGM Plugin)             3. BUILD & AUDIT (Software Factory)
─────────────────────────      ──────────────────────────────────      ──────────────────────────────────────────
• Feature Issue (#N)     ───►  factory-spec bridges Issue #N to:  ───► factory-build:
  (factory:triage)             🐘 /egm:egm-brainstorm → /egm:egm-draft   • Isolated branch or git worktree
                               🐠 /egm:egm-review → /egm:egm-resolve     • Scoped to spec's file boundaries
                               Marks Issue #N factory:ready-to-build     • Runs all project AGENTS.md gates
                                                                         • 🐠 factory-code-goldfish cold-audits
• Bug Issue (#N)         ──────────────────────────────────────────────►   git diff + test output vs. spec/issue
  (type:bug, factory:ready)    factory-bugfix (fast lane, no full RFC):  • Opens PR with "Closes #N"
                               Reproduces via failing test -> minimal fix
```

---

## Prerequisites

1. **Google Antigravity** (App, CLI, or IDE extension supporting `invoke_subagent`).
2. **Git** (`git`) and **GitHub CLI** (`gh`), authenticated via:
   ```bash
   gh auth login
   ```
3. **[Elephant-Goldfish Model (EGM)](https://github.com/google/elephant-goldfish-model)** plugin installed in Antigravity:
   ```bash
   agy plugin install https://github.com/google/elephant-goldfish-model
   ```
   *(Or install **Elephant-Goldfish Model** directly from the Antigravity Marketplace).*

---

## Installation

### Standard Install (From GitHub)

```bash
agy plugin install https://github.com/KarelJakubec/antigravity_software_factory
```

Or ask Antigravity directly in chat:
> `Install https://github.com/KarelJakubec/antigravity_software_factory`

### Live-Linked Local Install (For Factory Maintainers)

If you want to customize and evolve the factory locally while keeping your edits immediately live across all your projects:

1. Clone this repository into your workspace directory (for example `~/agy/workspace/antigravity_software_factory`).
2. Register the parent directory in `~/.gemini/config/plugins.json`:
   ```json
   {
     "entries": [
       {
         "path": "~/agy/workspace",
         "include_only": ["antigravity_software_factory"]
       }
     ]
   }
   ```
3. Any change saved in the repo takes effect on the next agent turn; `git commit && git push` publishes your updates.

---

## Included Skills & Subagents

| Component | Kind | Purpose |
| :--- | :--- | :--- |
| **`factory-onboard`** | Skill | Bootstraps any repository as a factory instance: detects stack & test commands, scaffolds `AGENTS.md`, `docs/designs/SITEMAP.md`, `.github/ISSUE_TEMPLATE/`, and creates `factory:*` GitHub labels. |
| **`factory-spec`** | Skill | Pulls GitHub Feature Issue `#N`, moves it to `factory:in-design`, orchestrates handoff through EGM (`/egm:egm-brainstorm` → `/egm:egm-draft` → `/egm:egm-review`), links `docs/designs/<feature>.md` on the issue, and marks it `factory:ready-to-build`. |
| **`factory-build`** | Skill | Implements an approved `docs/designs/<feature>.md` (and optional Issue `#N`) in an isolated branch or `git worktree`, enforces `AGENTS.md` verification gates, runs the zero-context `factory-code-goldfish` diff audit, and opens a PR (`Closes #N`). |
| **`factory-bugfix`** | Skill | Fast-lane bug workflow for GitHub Bug Issue `#N`: creates a `fix/` branch or worktree, reproduces the defect with a failing regression test first, applies the minimal fix, passes `AGENTS.md` gates + `factory-code-goldfish` audit, and opens a PR (`Closes #N`). |
| **`factory-code-goldfish`** | Subagent | Stateless, zero-chat-memory code auditor. Receives *only* the approved spec (or bug issue), `AGENTS.md`, `git diff`, and verification output—flagging scope creep, unverified assumptions, missing tests, and regressions before PR creation. |

---

## GitHub Issues Label State Machine

`factory-onboard` provisions these standard labels in each project repository via `gh label create`:

- `type:feature` / `type:bug` — Routes work between the spec-first EGM lane and the fast bugfix lane.
- `factory:triage` — Newly captured idea awaiting scoping.
- `factory:in-design` — Active EGM specification drafting & Goldfish design review.
- `factory:ready-to-build` — Approved `docs/designs/<feature>.md` committed; ready for autonomous execution.
- `factory:in-progress` — Active implementation in branch/worktree.
- `factory:in-review` — All `AGENTS.md` gates and `factory-code-goldfish` checks passed; PR open for human merge.

---

## Daily Playbook

### 1. Onboard a Project (Once per Repository)
Open the target repository in Antigravity and ask:
> *"Onboard this repository as a Software Factory instance."*

Then run `/egm:egm-bootstrap .` (optionally with `target_filename="EGM.md"` to preserve hand-written `README.md` files) and commit the baseline.

### 2. Ship a Feature (Spec-First Lane)
1. Create a **Feature Request** issue on GitHub (e.g., `#12`).
2. Start a chat and ask: *"Prepare an EGM specification from GitHub issue #12."*
   - Follow `/egm:egm-brainstorm` → `/egm:egm-draft` → `/egm:egm-review` → `/egm:egm-resolve`.
   - Commit the approved `docs/designs/<feature>.md` and let `factory-spec` mark `#12` `factory:ready-to-build`.
3. Start a **fresh chat** (preventing design-phase context pollution!) and ask:
   > *"Run factory-build for issue #12 (`docs/designs/<feature>.md`)."*
4. Review and merge the resulting Pull Request.

### 3. Fix a Bug (Fast Lane)
1. Create a **Bug Report** issue on GitHub (e.g., `#15`).
2. Start a fresh chat and ask:
   > *"Run factory-bugfix for GitHub issue #15."*
3. Review and merge the resulting Pull Request (complete with regression test and Code Goldfish report).

### 4. Periodic Drift Check
When returning to a project after time away, run:
```text
/egm:egm-drift-report docs/designs/
```
to ensure live code and checked-in specifications remain synchronized.

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
