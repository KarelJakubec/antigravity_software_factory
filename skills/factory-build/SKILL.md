---
name: factory-build
license: Apache-2.0
description: >-
  Implements an approved EGM design specification OR a well-scoped
  factory:ready-to-build GitHub Feature Issue in an isolated Git branch or
  worktree, enforces AGENTS.md verification gates, runs the zero-context
  factory-code-goldfish diff audit, and opens a Pull Request. Use when the user
  asks to build, implement, or execute an approved design doc or a
  factory:ready-to-build GitHub issue.
---

# Software Factory: Controlled Builder (`factory-build`)

Executes an approved **build contract**—either a checked-in EGM specification (`docs/designs/<feature>.md`) or a well-scoped `factory:ready-to-build` GitHub Issue (`#N`) authored via `factory-issue`—inside an isolated Git branch or worktree, verifies all `AGENTS.md` gates, runs an adversarial zero-context **Code Goldfish** diff audit, and delivers a clean Pull Request.

## Context Isolation Rule (Check First)

If `factory-build` is invoked **at the end of a multi-turn brainstorming or `factory-issue` authoring conversation**, do **not** write code directly in that polluted conversation context. Instead, spawn a fresh `self` subagent via `invoke_subagent` (`TypeName: "self"`, `Role: "Factory Isolated Builder"`) passing *only* the repository path, GitHub Issue `#N`, and/or `docs/designs/<feature>.md` path to execute Steps 1–6 below with a clean slate.

If you are already in a fresh conversation (or running as that delegated builder subagent), proceed directly with Step 1.

---

## Workflow

### Step 1: Preflight & Contract Lock

1. **Resolve Build Contract (EGM Design Doc or Ready-to-Build Issue)**:
   - Check if `docs/designs/<feature>.md` was specified or linked in `docs/designs/SITEMAP.md` / `gh issue view <N> --comments`.
   - If a `docs/designs/<feature>.md` exists, it is the **primary build contract** (alongside linked Issue `#N`, if any).
   - If no `docs/designs/<feature>.md` exists, inspect GitHub Issue `#N` (`gh issue view <N> --json number,title,body,labels,url`):
     - **Allowed Direct Build**: Issue `#N` is labeled `factory:ready-to-build` (or explicitly approved by the user for direct build) AND its body specifies clear **Acceptance Criteria** and **Target Scope & File Boundary**. Issue `#N` serves as the **primary build contract**.
     - **Hard Gate**: If neither an approved `docs/designs/<feature>.md` nor a well-scoped `factory:ready-to-build` issue exists, STOP and ask the user to clarify/scope it first via `factory-issue` (for small/medium features) or `factory-spec` + EGM (for architectural features).
2. **Load Calibration & Boundaries**:
   - Read `AGENTS.md` and the primary build contract.
   - Record:
     - Allowed file/directory boundaries (`Target Scope & File Boundary`) and protected paths from `AGENTS.md`.
     - Every mandatory build, lint, typecheck, and test gate from `AGENTS.md` and the build contract.
3. **Update GitHub State** (when linked to Issue `#N` and `gh` is authenticated):
   ```bash
   gh issue edit <N> --add-label "factory:in-progress" --remove-label "factory:ready-to-build"
   ```

### Step 2: Branch or `git worktree` Isolation

1. Inspect `git status --porcelain` and current branch (`git branch --show-current`).
2. Choose branch name `feat/issue-<N>-<slug>` (or `feat/<slug>` if no issue number is linked).
3. Isolate work cleanly:
   - If the working tree is clean on the default branch (`main`/`master`), create and switch to the feature branch (`git switch -c <branch>`), **or** create a sibling `git worktree` if parallel execution was requested.
   - If the working tree has unrelated uncommitted changes, do **not** mix work or stash destructively: create an isolated sibling `git worktree` (for example `../<repo>-worktrees/<branch-slug>`) off `HEAD`/`origin/main` and run all edits and verification commands inside that worktree.

### Step 3: Scoped Implementation & Testing

1. Implement the build contract step-by-step strictly within its declared `Target Scope & File Boundary`.
2. **No Silent Drift**: If implementation uncovers a contradiction in the contract or requires modifying protected/out-of-boundary files, pause and surface the discrepancy to the user rather than silently widening scope.
3. Write automated tests covering every acceptance criterion and error/edge condition specified in the contract.

### Step 4: Deterministic Verification Gates

1. Run **every** applicable verification command in `AGENTS.md` (build, lint/format, typecheck, unit/integration tests) plus any contract-specific checks.
2. If the change modifies a web UI and a local dev server + browser subagent are available, visually verify the affected flow in the browser.
3. Fix all errors and re-run until every gate exits `0`. Do not advance to Step 5 with failing checks.

### Step 5: Zero-Context Code Goldfish Audit (Mandatory)

1. Spawn a fresh, zero-chat-memory review subagent using `invoke_subagent`:
   - `TypeName`: `"factory-code-goldfish"`
   - `Role`: `"Code Goldfish Diff Auditor"`
   - `Prompt`: Provide **strictly factual references with zero conversational excuses or implementation narrative**:
     - Absolute path to the target repo/worktree
     - Path to `AGENTS.md`
     - Build contract: path to `docs/designs/<feature>.md` (if used) AND/OR the verbatim GitHub Issue `#N` title, body, acceptance criteria, and `Target Scope & File Boundary`
     - Base comparison ref (`main...HEAD` or working tree diff) and `git status --short` output
     - Exact commands and exit codes from Step 4 verification gates
2. Wait for the `factory-code-goldfish` report:
   - If `Verdict: BLOCK`: fix every blocking finding (unless a finding directly contradicts an explicit decision in the approved contract, in which case surface the conflict to the user), re-run Step 4 verification gates, and run one fresh `factory-code-goldfish` verification pass. Escalate to the user if still blocked after 2 remediation cycles.
   - If `Verdict: PASS`: proceed to Step 6.

### Step 6: Commit, Pull Request & Handoff

1. If a `docs/designs/<feature>.md` entry exists in `docs/designs/SITEMAP.md`, update its status to `In Review` (or `Implemented`).
2. Stage and commit only intended changes on the feature branch (verify `git status` so temporary/scratch files are excluded).
3. If `gh` is authenticated and a GitHub remote exists, push the branch (`git push -u origin <branch>`) and open a Pull Request via `gh pr create`:
   - Include `Closes #<N>` in the PR body when linked to Issue `#N`.
   - Reference `docs/designs/<feature>.md` when a design doc was used.
   - Include a concise checklist of `AGENTS.md` verification gates passed and the `factory-code-goldfish` verdict (plus any non-blocking notes).
   - Transition issue label:
     ```bash
     gh issue edit <N> --add-label "factory:in-review" --remove-label "factory:in-progress"
     ```
   *(If `gh` is not configured or the user requested local-only commits, stop after committing on the branch and present the ready-to-push summary and Goldfish audit results.)*
