---
name: factory-issue
license: Apache-2.0
description: >-
  Conversational "/grill-me"-style GitHub Issue authoring and intake router.
  Interviews the user against the live codebase to clarify requirements, edge
  cases, acceptance criteria, and file boundaries, creates the structured GitHub
  Issue via gh, right-sizes the execution lane (bugfix, direct ready-to-build
  feature, or full EGM spec), and optionally launches implementation immediately
  in a fresh subagent context. Use when the user wants to discuss, prepare,
  clarify, or create a new feature or bug issue in GitHub.
---

# Software Factory: Conversational Issue Authoring (`factory-issue`)

Turns a rough feature idea or bug symptom into a codebase-grounded, unambiguous GitHub Issue—and lets the user either **queue it in the backlog** or **jump straight into clean-context implementation** once they approve the issue.

Works both **standalone** (*"Let's prepare an issue for..."*) and **right after `/grill-me`** (*"Save what we just aligned on as a GitHub issue"*).

## Execution Constraints

1. **No Production Code Edits**: Never edit application source files or create feature branches while clarifying or drafting an issue.
2. **Codebase-Aware Questioning**: Always inspect `AGENTS.md` and relevant source files *before* interviewing the user so questions reflect how the project actually works.
3. **No Flattery or Rubber-Stamping**: Challenge vague requirements, missing failure handling, and hidden complexity directly. Do not use validating filler ("great idea", "makes total sense").
4. **Clean-Context Handoff**: If the user says to implement immediately after creating the issue in this same conversation, **never build inside the brainstorming chat context**—always delegate `factory-build` or `factory-bugfix` to a fresh `self` subagent via `invoke_subagent`.

---

## Workflow

### Step 1: Silent Codebase Grounding

1. Read `AGENTS.md` (and `docs/designs/SITEMAP.md` if present).
2. Run targeted searches/reads on the files or modules related to the user's request to identify:
   - Existing utilities, patterns, or data models that already exist.
   - Potential conflicts, protected paths, or affected tests.
   - Whether `gh` is authenticated (`gh auth status`).

### Step 2: Interactive Clarification ("Grill-Me" Loop)

*If the user already ran `/grill-me` in this conversation and resolved the open design questions, skip directly to Step 3.*

Otherwise, clarify the request in short, focused rounds (1–3 high-impact questions per turn; use `ask_question` when presenting concrete trade-off choices, or concise plain text for open-ended details):

- **If Feature Request**:
  - What exact user or system problem does this solve, and what is explicitly **out of scope**?
  - What happens on edge cases, invalid inputs, empty states, or downstream failures?
  - When two implementation approaches exist in the codebase, which trade-off does the user prefer?
- **If Bug Report**:
  - Exact observed behavior (error/symptom) vs. expected behavior?
  - Minimal reproduction trigger, inputs, or environment conditions?

Stop interviewing as soon as a fresh engineer (with zero memory of the chat) could read the resulting issue and know **what to build, which files are in bounds, and how to test it**.

### Step 3: Right-Size the Execution Lane & Preview Draft

Classify the work into one of three lanes so small tasks avoid unnecessary ceremony while risky changes still get full EGM review:

| Lane | Labels | Criteria | Next Stage |
| :--- | :--- | :--- | :--- |
| **1. Fast-Lane Bug** | `type:bug`, `factory:ready` | Localized defect with clear expected vs. observed behavior. | `factory-bugfix` |
| **2. Direct Ready-to-Build Feature** | `type:feature`, `factory:ready-to-build` | Well-scoped feature whose Acceptance Criteria and `Target Scope & File Boundary` are completely resolved during this interview. | `factory-build` (no separate `docs/designs/` doc needed) |
| **3. Architectural Feature (Full EGM)** | `type:feature`, `factory:in-design` | Cross-cutting architecture, new schemas/subsystems, or complex trade-offs needing multi-stage Goldfish design review. | `factory-spec` (`/egm:egm-brainstorm` → `/egm:egm-draft` → `/egm:egm-review`) |

Present the exact **GitHub Issue Preview** in chat for approval:
- **Proposed Title** (`[Feature]: ...` or `[Bug]: ...`)
- **Labels & Recommended Lane** (with 1-sentence reason)
- **Markdown Body**:
  - For Features: `## Problem / Motivation`, `## Desired Outcome`, `## Acceptance Criteria` (checkboxes), `## Target Scope & File Boundary` (exact files/directories allowed to change + existing helpers to reuse), and `## Constraints & Non-Goals`.
  - For Bugs: `## Observed Behavior`, `## Expected Behavior`, `## Steps to Reproduce`, `## Suspected Area / Context` (code pointers discovered in Step 1).

**Approval Gate**: Ask the user to confirm (*"Let me know if you want edits, or confirm to create this issue on GitHub—and tell me if you want to implement it right away or leave it in the backlog."*). Do **not** call `gh issue create` until the user approves.

### Step 4: Create the GitHub Issue (`gh issue create`)

1. Write the approved Markdown body to a temporary scratch file (e.g., `/tmp/factory_issue_body.md` or your session scratch directory) so backticks and quotes are preserved verbatim.
2. Create the issue via `gh issue create`:
   ```bash
   gh issue create --title "<approved-title>" --label "<label1>,<label2>" --body-file /tmp/factory_issue_body.md
   ```
   *(If `factory:*` labels have not been provisioned in the repo yet, retry without missing labels or suggest `factory-onboard`.)*
3. Remove the temporary body file and display the created GitHub Issue `#N` link.

### Step 5: Post-Creation Routing (Immediate Clean Build vs. Backlog vs. EGM)

Follow the user's chosen next action:

- **Option A — "Implement it now" (for Lane 1 Bugs or Lane 2 `factory:ready-to-build` Features)**:
  - **Mandatory Context Isolation**: Do NOT implement in the current chat context. Invoke a fresh `self` subagent via `invoke_subagent`:
    - `TypeName`: `"self"`
    - `Role`: `"Factory Isolated Builder"`
    - `Prompt`: Supply ONLY:
      1. Repository root path
      2. GitHub Issue `#N` (number and URL)
      3. Instruction: *"Execute the `factory-build` skill (or `factory-bugfix` skill for `type:bug`) for GitHub Issue `#N` from scratch in a clean context. Read `AGENTS.md` and `gh issue view #N`, isolate in a branch or `git worktree`, run all `AGENTS.md` verification gates, run `factory-code-goldfish`, and open/prepare the Pull Request (`Closes #N`). Return the PR link / branch summary and the Code Goldfish verdict."*
  - Wait for the builder subagent to finish and relay its summary, PR URL, and Code Goldfish report to the user.
- **Option B — "Run full EGM design spec" (for Lane 3 Architectural Features)**:
  - Hand off to `factory-spec` (Mode A) and guide the user through `/egm:egm-brainstorm` → `/egm:egm-draft` → `/egm:egm-review`.
- **Option C — "Save for later" (Backlog)**:
  - Confirm Issue `#N` is queued on GitHub with its `factory:*` label and stop cleanly.
