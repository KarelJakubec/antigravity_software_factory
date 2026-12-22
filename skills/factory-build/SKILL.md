---
name: factory-build
license: Apache-2.0
description: >-
  Implements an approved EGM design specification (and linked GitHub Issue) in
  an isolated Git branch or worktree, enforces AGENTS.md verification gates,
  runs the zero-context factory-code-goldfish diff audit, and opens a Pull Request.
  Use when the user asks to build, implement, or execute an approved design doc
  or a factory:ready-to-build GitHub issue.
---

# Software Factory: Controlled Spec Builder (`factory-build`)

Executes a human-approved EGM specification (`docs/designs/<feature>.md`) inside an isolated Git branch or worktree, verifies all `AGENTS.md` gates, runs an adversarial zero-context **Code Goldfish** diff audit, and delivers a clean Pull Request.

## Workflow

### Step 1: Preflight & Spec Lock

1. **Resolve Spec & Issue**:
   - Locate `docs/designs/<feature>.md`. If the user supplied only a GitHub Issue `#N`, check `docs/designs/SITEMAP.md` and `gh issue view <N> --comments` to locate the linked design doc.
   - **Hard Gate**: If no design document exists for a feature request, STOP and tell the user to run `factory-spec` (EGM design flow) first—unless the user explicitly instructs an ad-hoc build override.
2. **Load Calibration & Boundaries**:
   - Read `AGENTS.md` and `docs/designs/<feature>.md`.
   - Record:
     - Allowed file/directory boundaries (`Target Scope & File Boundary`) and protected paths from `AGENTS.md`.
     - Every mandatory build, lint, typecheck, and test gate from `AGENTS.md` and the design doc.
3. **Update GitHub State** (when linked to Issue `#N` and `gh` is authenticated):
   ```bash
   gh issue edit <N> --add-label "factory:in-progress" --remove-label "factory:ready-to-build"
   ```

### Step 2: Branch or `git worktree` Isolation

1. Inspect `git status --porcelain` and current branch (`git branch --show-current`).
2. Choose branch name `feat/issue-<N>-<slug>` (or `feat/<slug>` if no issue number is linked).
3. Isolate work cleanly:
   - If the working tree is clean on the default branch (`main`/`master`), create and switch to the feature branch (`git switch -c <branch>`), **or** create a sibling `git worktree` if the user requested parallel execution.
   - If the working tree has unrelated uncommitted changes, do **not** mix work or stash destructively: create an isolated sibling `git worktree` (for example `../<repo>-worktrees/<branch-slug>`) off `HEAD`/`origin/main` and perform all implementation and testing inside that worktree.

### Step 3: Scoped Implementation & Testing

1. Implement the approved specification step-by-step strictly within its declared `Target Scope & File Boundary`.
2. **No Silent Spec Drift**: If implementation uncovers a contradiction in the spec or requires modifying protected/out-of-boundary files, pause and ask the user for authorization or a spec amendment rather than silently widening scope.
3. Write automated tests covering every acceptance criterion and error/edge condition specified in `docs/designs/<feature>.md`.

### Step 4: Deterministic Verification Gates

1. Run **every** applicable verification command in `AGENTS.md` (build, lint/format, typecheck, unit/integration tests) plus any feature-specific checks in the design doc.
2. If the change modifies a web UI and a local dev server + browser subagent are available, visually verify the affected flow in the browser.
3. Fix all errors and re-run until every gate exits `0`. Do not advance to Step 5 with failing checks.

### Step 5: Zero-Context Code Goldfish Audit (Mandatory)

1. Spawn a fresh, zero-chat-memory review subagent using `invoke_subagent`:
   - `TypeName`: `"factory-code-goldfish"`
   - `Role`: `"Code Goldfish Diff Auditor"`
   - `Prompt`: Provide **strictly factual references with zero conversational excuses or implementation narrative**:
     - Absolute path to the target repo/worktree
     - Path to `AGENTS.md`
     - Path to `docs/designs/<feature>.md` (and Issue `#N` summary if linked)
     - Base comparison ref (`main...HEAD` or working tree diff) and `git status --short` output
     - Exact commands and exit codes from Step 4 verification gates
2. Wait for the `factory-code-goldfish` report:
   - If `Verdict: BLOCK`: fix every blocking finding (unless a finding directly contradicts an explicit decision in `docs/designs/<feature>.md`, in which case surface the conflict to the user), re-run Step 4 verification gates, and run one fresh `factory-code-goldfish` verification pass. Escalate to the user if still blocked after 2 remediation cycles.
   - If `Verdict: PASS`: proceed to Step 6.

### Step 6: Commit, Pull Request & Handoff

1. Update `docs/designs/SITEMAP.md` status to `In Review` (or `Implemented`).
2. Stage and commit only intended changes on the feature branch (verify `git status` so temporary/scratch files are excluded).
3. If `gh` is authenticated and a GitHub remote exists, push the branch (`git push -u origin <branch>`) and open a Pull Request via `gh pr create`:
   - Include `Closes #<N>` in the PR body when linked to Issue `#N`.
   - Link `docs/designs/<feature>.md`.
   - Include a concise checklist of `AGENTS.md` verification gates passed and the `factory-code-goldfish` verdict (plus any non-blocking notes).
   - Transition issue label:
     ```bash
     gh issue edit <N> --add-label "factory:in-review" --remove-label "factory:in-progress"
     ```
   *(If `gh` is not configured or the user asked for local-only commits, stop after committing on the branch and present the ready-to-push summary and Goldfish audit results.)*
