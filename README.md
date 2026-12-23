# Antigravity Software Factory

A lightweight, spec-driven **multi-project software factory** plugin for [Google Antigravity](https://antigravity.google). It combines **conversational GitHub Issue authoring**, the **[Elephant-Goldfish Model (EGM)](https://github.com/google/elephant-goldfish-model)**, isolated Git branches/worktrees, per-project verification gates (`AGENTS.md`), and a zero-context **Code Goldfish** diff auditor.

Built for solo developers and lean teams managing multiple distinct codebases at **\$0 extra infrastructure cost**: install the factory once globally, then calibrate each repository in minutes.

---

## How It Is Designed to Be Used (Core Philosophy)

Unstructured AI coding chats fail in two predictable ways:
1. **Context Pollution & Self-Grading Bias:** When one long chat thread brainstorms an idea, writes the code, and reviews its own work, the model inherits every discarded tangent and unstated assumption—rationalizing bugs instead of catching them.
2. **One-Size-Fits-All Ceremony:** Forcing a 5-stage architectural design review on a 25-line bug fix or well-bounded tweak slows solo developers down, so they abandon process altogether.

**Antigravity Software Factory** solves both problems through **Conversational Intake + Three Right-Sized Lanes + Strict Context Isolation**:

```text
0. CONVERSATIONAL INTAKE (factory-issue / /grill-me)
────────────────────────────────────────────────────────────────────────────────────────────
Talk to Antigravity inside your repo → Agent silently inspects code & asks clarifying questions
→ Previews structured issue → You say "I like it" → Published via `gh issue create` (#N)
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          ▼                              ▼                              ▼
   LANE 1: BUGFIX               LANE 2: DIRECT FEATURE         LANE 3: ARCHITECTURAL FEATURE
(type:bug, factory:ready)    (type:feature,                 (type:feature, factory:in-design)
                              factory:ready-to-build)
          │                              │                              │
          │                              │                   🐘 /egm:egm-brainstorm → /egm:egm-draft
          │                              │                   🐠 /egm:egm-review → /egm:egm-resolve
          │                              │                   Commits docs/designs/<feature>.md
          ▼                              ▼                              ▼
   factory-bugfix                  factory-build                  factory-build
(Fresh builder context)        (Fresh builder context)        (Fresh builder context)
  • Isolated fix/ branch         • Isolated feat/ branch        • Isolated feat/ branch
    or git worktree                or git worktree                or git worktree
  • Red-first failing test       • Scoped to Issue #N's         • Scoped to EGM spec's
  • Minimal root-cause fix         Target File Boundary           Target File Boundary
  • All AGENTS.md gates pass     • All AGENTS.md gates pass     • All AGENTS.md gates pass
          │                              │                              │
          └──────────────────────────────┼──────────────────────────────┘
                                         ▼
                    🐠 ZERO-CONTEXT CODE GOLDFISH AUDIT
                 (factory-code-goldfish read-only subagent)
       Receives ONLY contract (Spec / Issue #N) + AGENTS.md + git diff + test logs
       Zero memory of brainstorming or coding → Blocks PR on drift/gaps → Opens PR (Closes #N)
```

### Why Context Stays Clean Even When You Build Immediately

When you finish preparing an issue with `factory-issue` and say *"Okay, I like the issue—now implement it"* in the **exact same chat**, the factory **does not write code inside that brainstorming thread**. Instead, it automatically spawns `factory-build` (or `factory-bugfix`) inside a **fresh `self` subagent** that starts with zero chat history—reading *only* the newly created GitHub Issue `#N` and `AGENTS.md`—and then spawns a second fresh `factory-code-goldfish` subagent to audit the resulting `git diff`.

---

## Prerequisites

1. **Google Antigravity** (App, CLI, or IDE extension supporting `invoke_subagent`).
2. **Git** (`git`) and **GitHub CLI** (`gh`), authenticated and wired to Git:
   ```bash
   gh auth login
   gh auth setup-git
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

If you want to customize and evolve the factory locally while keeping edits immediately live across all your projects:

1. Clone this repository into your workspace directory (e.g., `~/agy/workspace/antigravity_software_factory`).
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

| Component | Kind | When to Use It |
| :--- | :--- | :--- |
| **`factory-onboard`** | Skill | **Once per repository.** Detects stack & test commands, scaffolds `AGENTS.md`, `docs/designs/SITEMAP.md`, `.github/ISSUE_TEMPLATE/`, and provisions `factory:*` GitHub labels. |
| **`factory-issue`** | Skill | **Starting any feature or bug.** Conducts a codebase-aware `/grill-me`-style interview, previews a structured GitHub Issue, publishes `#N` via `gh issue create`, right-sizes the lane, and can immediately launch a clean-context build. |
| **`factory-spec`** | Skill | **Large / architectural features (Lane 3).** Bridges GitHub Issue `#N` through EGM (`/egm:egm-brainstorm` → `/egm:egm-draft` → `/egm:egm-review`), updates `docs/designs/SITEMAP.md`, and marks `#N` `factory:ready-to-build`. |
| **`factory-build`** | Skill | **Building features (Lane 2 & Lane 3).** Implements either an approved `docs/designs/<feature>.md` *or* a well-scoped `factory:ready-to-build` Issue `#N` in a branch/worktree, runs `AGENTS.md` gates, runs `factory-code-goldfish`, and opens a PR (`Closes #N`). |
| **`factory-bugfix`** | Skill | **Fixing bugs (Lane 1).** Reproduces Bug Issue `#N` with a failing regression test first, applies the minimal fix in a `fix/` branch/worktree, runs `AGENTS.md` gates + `factory-code-goldfish`, and opens a PR (`Closes #N`). |
| **`factory-code-goldfish`** | Subagent | **Automatic post-build gate.** Stateless, zero-chat-memory auditor checking `git diff` and test output strictly against the spec/issue and `AGENTS.md` before a PR is opened. |

---

## Step-by-Step Practical Guide

### Step 0: Onboard Each Project Once (5 Minutes)

Open a project repository as your active workspace in Antigravity (keep one workspace per project so contexts never mix):

1. **Calibrate the repo:**
   > *"Onboard this repository as a Software Factory instance."*
   
   Inspect the generated `AGENTS.md` to confirm your build, lint, typecheck, and test commands are exact.
2. **Bootstrap codebase memory for EGM:**
   ```text
   /egm:egm-bootstrap .
   ```
   *(Pass `target_filename="EGM.md"` if you want to keep existing hand-written `README.md` files untouched.)*
3. **Commit the baseline** (`AGENTS.md`, `docs/designs/SITEMAP.md`, `.github/ISSUE_TEMPLATE/`, and bootstrapped docs) to `main`.

---

### Workflow 1: Discuss an Idea → Create GitHub Issue → Build Immediately (Most Common)

You don't need to open a browser to file tickets. Talk directly to Antigravity inside your project workspace:

1. **Start the conversation** (either directly or after running `/grill-me`):
   > *"I want to add retry backoff when webhook delivery fails. Let's prepare a GitHub issue for it."*
2. **Answer 1–2 rounds of codebase-grounded questions:**
   `factory-issue` silently reads your existing webhook and retry code first, then asks targeted questions (e.g., max retries, retryable HTTP status codes, dead-letter behavior, out-of-scope items).
3. **Approve the preview:**
   `factory-issue` shows the exact title, labels (`type:feature, factory:ready-to-build`), Acceptance Criteria, and `Target Scope & File Boundary`. Once you like it, say:
   > *"Okay, I like the issue—create it and start implementation."*
4. **Automatic clean-context execution:**
   - Creates Issue `#42` on GitHub via `gh issue create`.
   - Spawns a **fresh builder subagent** (with zero brainstorming clutter) that checks out `feat/issue-42-webhook-retry`, implements within the declared file boundary, passes every command in `AGENTS.md`, passes `factory-code-goldfish`, and opens a Pull Request (`Closes #42`).
5. **You review and merge the PR.**

> **Batching Ideas into Your Backlog:** At Step 3, you can also say *"Looks good, create it and leave it in the backlog for later."* That lets you rapidly grill and queue 4–5 sharp issues in one sitting, then build any of them later in a new chat with *"Build GitHub issue #42."*

---

### Workflow 2: Large / Architectural Feature (Full EGM Elephant + Goldfish Pipeline)

When `factory-issue` (or your own judgment) flags a feature as cross-cutting—new data models, tricky concurrency, security boundaries, or multiple competing designs—use **Lane 3**:

1. **Create the issue in design mode:**
   During `factory-issue`, approve it as `type:feature, factory:in-design` (say `#50`).
2. **Run the EGM Design & Cold-Review Loop:**
   - `/egm:egm-brainstorm` — Stress-test concepts with the 7-lens Goldfish swarm (`concepts_brief.md`).
   - `/egm:egm-draft` — Draft `docs/designs/<feature>.md` section-by-section with explicit `Target Scope & File Boundary`.
   - `/egm:egm-review docs/designs/<feature>.md` and `/egm:egm-resolve` — Let fresh zero-context Goldfish personas (*Design Critic, Naive Reader, Codebase Auditor, Implementation Readiness, Zoom Out*) attack blind spots before code is written.
3. **Finalize & mark ready to build:**
   > *"Finalize factory-spec for issue #50 with `docs/designs/<feature>.md`."*
   
   Commit the approved design doc.
4. **Build in a fresh chat:**
   Open a new conversation and say:
   > *"Run factory-build for issue #50."*

---

### Workflow 3: Fast-Lane Bug Fix

1. **Talk through or paste the bug:**
   > *"Users get a 500 when submitting an empty filter array on `/api/search`. Let's file a bug issue and fix it."*
2. **Approve & execute:**
   `factory-issue` inspects `/api/search`, confirms expected behavior (e.g., return `200` with unfiltered results or `400` validation error), creates Bug Issue `#51` (`type:bug, factory:ready`), and launches `factory-bugfix` in a clean subagent:
   - Creates `fix/issue-51-empty-search-filter`.
   - Writes a **failing regression test first** (proving reproduction).
   - Applies the minimal fix, passes all `AGENTS.md` gates, runs `factory-code-goldfish`, and opens a PR (`Closes #51`).

---

### Workflow 4: Keeping Multiple Projects Healthy Over Time

- **Preventing Documentation Drift:** When returning to a project after weeks on other repositories, run:
  ```text
  /egm:egm-drift-report docs/designs/
  ```
  to detect and reconcile any divergence between checked-in specs and live code.
- **Compounding Factory Intelligence:** Whenever you correct a project-specific convention during PR review, run **`/learn`** so that repository's `AGENTS.md` permanently absorbs the rule for future builds.

---

## GitHub Issues Label State Machine

Provisioned automatically per repository by `factory-onboard`:

| Label | Meaning |
| :--- | :--- |
| `type:feature` | Feature or architectural change (Lane 2 or Lane 3). |
| `type:bug` | Defect routed to red-first regression test + minimal fix (Lane 1). |
| `factory:triage` | Raw idea captured on GitHub web/mobile awaiting `factory-issue` clarification. |
| `factory:ready` | Clarified bug report ready for `factory-bugfix`. |
| `factory:in-design` | Active EGM specification drafting & Goldfish design review (`factory-spec`). |
| `factory:ready-to-build` | Approved build contract (either `docs/designs/<feature>.md` or scoped `factory-issue`) ready for `factory-build`. |
| `factory:in-progress` | Active implementation running in an isolated branch or `git worktree`. |
| `factory:in-review` | All `AGENTS.md` gates and `factory-code-goldfish` audit passed; PR open for human merge. |

---

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
