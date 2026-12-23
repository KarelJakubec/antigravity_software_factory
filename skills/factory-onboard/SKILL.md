---
name: factory-onboard
license: Apache-2.0
description: >-
  Bootstraps a project repository as an Antigravity Software Factory instance.
  Use when the user asks to onboard, initialize, or calibrate a repository for
  the software factory, set up AGENTS.md, docs/designs/, GitHub Issue forms,
  and factory:* GitHub labels.
---

# Software Factory: Project Onboarding (`factory-onboard`)

Calibrates a repository as a self-contained Software Factory instance while preserving existing project files and documentation.

## Workflow

### Step 1: Discover Repository Stack & Toolchain

1. Confirm the repository root (`git rev-parse --show-toplevel`) and check `git remote -v`.
2. Inspect root manifests and scripts (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`, `BUILD.bazel`, `cdk.json`, `ProjectSettings/`, `.github/workflows/`, etc.) to determine:
   - Primary languages, frameworks, and package manager.
   - Exact commands for **install**, **build**, **lint/format**, **typecheck**, and **test**.
   - High-level directory layout and sensitive/protected paths (migrations, infra, lockfiles, deployment configs).
3. Check whether GitHub CLI (`gh`) is installed and authenticated (`which gh` and `gh auth status`).
   - If `gh` is missing or unauthenticated, continue all local scaffolding and include the one-time setup command (`sudo apt install gh && gh auth login`) in your final summary.

### Step 2: Scaffold Local Factory Artifacts (Non-Destructive)

1. **`AGENTS.md`**:
   - Read [AGENTS.template.md](../../resources/AGENTS.template.md).
   - If `AGENTS.md` does not exist at the repository root, create it populated with the real commands and directory boundaries discovered in Step 1 (leave zero HTML placeholder comments behind).
   - If `AGENTS.md` already exists, do **not** overwrite it; inspect whether it lacks a `Deterministic Verification Gates` section and offer/apply a clean additive edit.
   - Keep `AGENTS.md` strictly factual and concise—no conversational prose or feature wishlists.

2. **`docs/designs/SITEMAP.md`**:
   - If `docs/designs/SITEMAP.md` does not exist, create it with an index table:
     ```markdown
     # Design Specifications Sitemap

     Index of Elephant-Goldfish Model (EGM) specifications for this repository.

     | Feature / Design | GitHub Issue | Status | Summary |
     | :--- | :--- | :--- | :--- |
     ```

3. **GitHub Issue Forms (`.github/ISSUE_TEMPLATE/`)**:
   - Read [feature.yml](../../resources/github/ISSUE_TEMPLATE/feature.yml) and [bug.yml](../../resources/github/ISSUE_TEMPLATE/bug.yml).
   - Copy them to `.github/ISSUE_TEMPLATE/feature.yml` and `.github/ISSUE_TEMPLATE/bug.yml`. If either file already exists, ask the user before overwriting.

### Step 3: Provision GitHub State-Machine Labels

If `gh` is installed, authenticated, and the repository has a GitHub remote, create or update the standard factory labels idempotently:

```bash
gh label create "type:feature" --color "1D76DB" --description "New capability routed through EGM or direct ready-to-build workflow" --force
gh label create "type:bug" --color "D73A4A" --description "Defect routed through fast-lane regression-test + fix workflow" --force
gh label create "factory:triage" --color "EDEDED" --description "Newly logged item awaiting conversational scoping" --force
gh label create "factory:ready" --color "BFD4F2" --description "Clarified bug report ready for factory-bugfix" --force
gh label create "factory:in-design" --color "5319E7" --description "Active EGM specification drafting and Goldfish review" --force
gh label create "factory:ready-to-build" --color "0E8A16" --description "Approved design spec committed; ready for factory-build" --force
gh label create "factory:in-progress" --color "FBCA04" --description "Active implementation in branch or git worktree" --force
gh label create "factory:in-review" --color "006B75" --description "Verification gates and Code Goldfish passed; PR open" --force
```

### Step 4: Verify Gates & Guide EGM Bootstrap

1. Smoke-check that the test/lint commands recorded in `AGENTS.md` exist (e.g., verify scripts in `package.json` or tool binaries). Ask the user to confirm or adjust any uncertain gate command.
2. Do **not** auto-commit; leave changes unstaged for user inspection and summarize created files.
3. Recommend the two final onboarding steps to the user:
   - Run `/egm:egm-bootstrap .` (suggest passing `target_filename="EGM.md"` if the repo already has curated human-maintained `README.md` files that should not be rewritten) to build bottom-up Elephant architectural memory.
   - Review and commit the baseline onboarding files to `main`.
