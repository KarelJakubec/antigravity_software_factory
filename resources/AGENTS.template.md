# AGENTS.md — Project Factory Calibration

> Keep this file concise and factual. It defines the stack, architecture boundaries, and deterministic verification gates for coding and review agents operating in this repository. Do not store feature brainstorms here; approved feature designs belong in `docs/designs/`.

## 1. Project Overview

- **Purpose**: <!-- 1-2 sentences describing what this repository builds -->
- **Primary Stack**: <!-- Language(s), runtime version, framework, package manager -->
- **Entry Points**: <!-- Main binaries, services, apps, or packages -->

## 2. Deterministic Verification Gates (Mandatory Before PR / Merge)

Every `factory-build` and `factory-bugfix` run MUST execute and pass all applicable gates below before requesting review:

- **Install / Sync**: `<!-- e.g. npm ci / uv sync / cargo fetch -->`
- **Build**: `<!-- e.g. npm run build / cargo build -->`
- **Format / Lint**: `<!-- e.g. npm run lint / ruff check . -->`
- **Typecheck**: `<!-- e.g. npm run typecheck / mypy . -->`
- **Test Suite**: `<!-- e.g. npm test / pytest -->`

## 3. Architecture & Directory Boundaries

- `<!-- src/ or pkg/ -->`: <!-- Core responsibility -->
- `<!-- tests/ -->`: <!-- Test organization and conventions -->
- `docs/designs/`: Checked-in Elephant-Goldfish Model (EGM) feature specifications and `SITEMAP.md`.
- **Protected / Do-Not-Modify Without Explicit Approval**:
  - <!-- e.g. production migrations, lockfiles, deployment secrets, CI workflows -->

## 4. Coding & Testing Invariants

- Every bug fix MUST include a regression test that fails without the fix and passes with it.
- Every feature implementation MUST stay within the `Target Scope & File Boundary` declared in its approved `docs/designs/<feature>.md` spec.
- Prefer reusing existing project utilities over introducing new dependencies.
