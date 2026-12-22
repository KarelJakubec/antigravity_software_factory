---
name: factory-spec
license: Apache-2.0
description: >-
  Bridges a GitHub Feature Issue into the Elephant-Goldfish Model (EGM) design
  workflow and marks the issue ready to build once the design doc is approved.
  Use when the user asks to spec, design, or prepare an EGM specification from
  a GitHub issue, or finalize an approved EGM spec back to a GitHub issue.
---

# Software Factory: GitHub Issue ↔ EGM Spec Bridge (`factory-spec`)

Connects a GitHub Feature Issue (`#N`) to the Elephant-Goldfish Model (EGM) specification lifecycle so nothing enters `factory-build` without a Goldfish-reviewed, human-approved design document in `docs/designs/`.

## Modes of Operation

Determine from the user's request and workspace files which mode applies:

- **Mode A — Intake (`Issue #N` → Start EGM Design)**: No approved `docs/designs/<feature>.md` exists yet for Issue `#N`.
- **Mode B — Finalize (`Approved docs/designs/<feature>.md` → Mark `factory:ready-to-build`)**: The EGM specification has been drafted, reviewed, and approved by the user, and needs to be registered and linked to Issue `#N`.

---

## Mode A: Intake from GitHub Issue `#N`

1. **Fetch Issue & Project Context**:
   - Run `gh issue view <N> --json number,title,body,labels,url` (if `gh` is unavailable, ask the user to install/authenticate `gh` or paste the issue details).
   - Read `AGENTS.md`, `docs/designs/SITEMAP.md`, and root `README.md` / `EGM.md` (if present) to map affected modules and existing architecture constraints.
2. **Transition Issue State**:
   - When `gh` is available, mark the issue in design:
     ```bash
     gh issue edit <N> --add-label "factory:in-design" --remove-label "factory:triage"
     ```
3. **Prepare Grounded Intake Brief (No Code Edits)**:
   - Do **not** modify production source code during `factory-spec`.
   - Write a concise intake brief file (`issue_<N>_intake.md` in your session scratch/artifact directory, or `.dev/issue_<N>_intake.md` if no artifact directory exists) containing:
     - GitHub Issue `#N` title, URL, problem statement, and requested acceptance criteria.
     - Relevant existing modules, reusable utilities, and `AGENTS.md` verification gates discovered in the repo.
     - Key architectural questions or edge cases to resolve during EGM brainstorming.
4. **Handoff to EGM Slash Commands**:
   - Note that EGM skills are user-invoked slash commands (`disable-model-invocation: true`). Present the link to the intake brief and give the user the exact 3-step EGM sequence:
     1. `/egm:egm-brainstorm` — Stress-test the concept with the Goldfish swarm using the Issue `#N` intake brief (`concepts_brief.md`).
     2. `/egm:egm-draft` — Author `docs/designs/<feature>.md` section-by-section (ensure it includes an explicit `Target Scope & File Boundary` section and references Issue `#N`).
     3. `/egm:egm-review docs/designs/<feature>.md` (followed by `/egm:egm-resolve`) — Run the zero-context Goldfish design review.
   - Tell the user: once they approve the design doc, say **"Finalize factory-spec for issue #N with `docs/designs/<feature>.md`."**

---

## Mode B: Finalize Approved Specification for Issue `#N`

1. **Validate Design Readiness**:
   - Read `docs/designs/<feature>.md`.
   - Verify that it explicitly specifies:
     - Concrete acceptance behavior / invariants.
     - Affected files or directories (`Target Scope & File Boundary`).
     - Verification / test expectations compatible with `AGENTS.md`.
   - If any of these three items is missing, point out the gap and ask whether to add it before marking the issue ready to build.
2. **Update `docs/designs/SITEMAP.md`**:
   - Add or update the row for `[<feature>.md](<feature>.md)` referencing `#<N>`, status `Approved (Ready to Build)`, and a 1-sentence summary.
3. **Sync Back to GitHub Issue `#N`**:
   - Post a concise comment on Issue `#N` recording the approved specification path (`docs/designs/<feature>.md`) and transition labels:
     ```bash
     gh issue comment <N> --body "Approved EGM specification committed/prepared at \`docs/designs/<feature>.md\`. Ready for \`factory-build\`."
     gh issue edit <N> --add-label "factory:ready-to-build" --remove-label "factory:in-design"
     ```
4. **Clean-Context Handoff**:
   - Remind the user to commit `docs/designs/<feature>.md` and `docs/designs/SITEMAP.md` (or commit them if explicitly asked), then **open a fresh conversation** to run `factory-build` on Issue `#N` so design-phase chat history does not pollute implementation.
