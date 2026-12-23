---
name: factory-bugfix
license: Apache-2.0
description: >-
  Fast-lane bug resolution workflow for GitHub Bug Issues or direct defect
  reports. Reproduces the bug with a failing regression test first, applies
  the minimal root-cause fix in an isolated branch or worktree, enforces
  AGENTS.md gates, runs the factory-code-goldfish audit, and opens a PR.
---

# Software Factory: Fast-Lane Bug Resolver (`factory-bugfix`)

Resolves bugs without the ceremony of a full 5-stage EGM design doc while maintaining strict engineering discipline: **reproduce with a failing test first, fix minimally, verify all `AGENTS.md` gates, and pass a zero-context Code Goldfish diff audit**.

## Context Isolation Rule (Check First)

If `factory-bugfix` is triggered **at the end of a multi-turn brainstorming or `factory-issue` intake chat**, delegate execution of Steps 1–6 to a fresh `self` subagent via `invoke_subagent` (`TypeName: "self"`, `Role: "Factory Isolated Bugfixer"`), passing *only* the repository path and GitHub Issue `#N` (or verbatim defect report) so troubleshooting starts with a clean context window. If already in a fresh conversation (or running inside that delegated subagent), proceed directly with Step 1.

---

## Workflow

### Step 1: Defect Intake & Architectural Guardrail

1. **Load Bug Details**:
   - If given a GitHub Issue `#N`, run `gh issue view <N> --json number,title,body,labels,url`.
   - If given a raw error/symptom without an issue number and `gh` is authenticated, offer `factory-issue` / `gh issue create --label "type:bug,factory:in-progress"` or proceed directly on a local `fix/` branch per user preference.
2. **Load Project Calibration**:
   - Read `AGENTS.md` to identify test commands, architecture boundaries, and protected paths.
3. **Scope Check**:
   - Locate the root cause in the codebase.
   - **Guardrail**: If fixing the defect requires a breaking architectural redesign, schema migration, or broad new feature logic rather than a localized defect fix, STOP and recommend routing the issue through `factory-spec` (EGM design workflow) first.
4. **Update GitHub Label** (when linked to Issue `#N` and `gh` is authenticated):
   ```bash
   gh issue edit <N> --add-label "factory:in-progress" --remove-label "factory:ready,factory:triage"
   ```

### Step 2: Branch or `git worktree` Isolation

1. Check `git status --porcelain`.
2. Create branch `fix/issue-<N>-<slug>` (or `fix/<slug>`):
   - Use `git switch -c <branch>` if the working tree is clean on the default branch.
   - Use an isolated sibling `git worktree` if the current working tree has uncommitted changes from another task.

### Step 3: Red-First Reproduction (Failing Regression Test)

1. Write a focused automated regression test that exercises the reported reproduction steps / input.
2. Run the test **before** modifying production logic and confirm it **fails** for the expected reason.
   - *Exception*: If the defect occurs in a layer with no automated test harness (e.g., purely visual CSS layout or external hardware script), record exact deterministic reproduction evidence before applying the fix.

### Step 4: Minimal Root-Cause Fix & Verification Gates

1. Apply the smallest, cleanest fix addressing the root cause. Avoid drive-by refactors, formatting churn in untouched files, or new dependencies.
2. Re-run the new regression test and confirm it **passes**.
3. Run **every** mandatory build, lint, typecheck, and test gate listed in `AGENTS.md` until all exit `0`.

### Step 5: Zero-Context Code Goldfish Audit (Mandatory)

1. Invoke `factory-code-goldfish` via `invoke_subagent`:
   - `TypeName`: `"factory-code-goldfish"`
   - `Role`: `"Code Goldfish Bugfix Auditor"`
   - `Prompt`: Pass strictly factual inputs with zero conversational narrative:
     - Absolute path to the target repo/worktree
     - Path to `AGENTS.md`
     - Verbatim bug report / GitHub Issue `#N` description (observed vs. expected behavior)
     - Base diff ref (`main...HEAD` or working tree diff) and `git status --short`
     - Evidence of Red-to-Green regression test execution and `AGENTS.md` gate results
2. If `factory-code-goldfish` returns `Verdict: BLOCK`, resolve all blocking items, re-run Step 4 gates, and re-verify with a fresh `factory-code-goldfish` call (escalating to the user if unresolved after 2 rounds).

### Step 6: Commit, Pull Request & Handoff

1. Stage and commit only the regression test and minimal fix with a clear commit message.
2. If `gh` is authenticated and a GitHub remote exists, push (`git push -u origin <branch>`) and open a Pull Request via `gh pr create`:
   - Include `Closes #<N>` (when linked to Issue `#N`).
   - Document: Root Cause, Fix Summary, Regression Test added, `AGENTS.md` gates passed, and `factory-code-goldfish` verdict.
   - Update Issue `#N` label:
     ```bash
     gh issue edit <N> --add-label "factory:in-review" --remove-label "factory:in-progress"
     ```
   *(If working local-only or `gh` is not yet configured, stop after committing on the `fix/` branch and present the ready-to-push summary.)*
