# Contributing to Buttress

Thank you for helping improve **Buttress**. Whether you are fixing an architectural analysis edge case, improving LibCST auto-remediation rules, refining the monochrome Web UI, or improving documentation, please follow the standards below.

---

## Development Setup

Requires **Python `>= 3.10`** and [`uv`](https://docs.astral.sh/uv/) (or `pip` inside a virtual environment):

```bash
git clone https://github.com/v3ravani/buttress.git
cd buttress
uv sync --extra dev
uv run buttress doctor
```

If developing against Browser E2E tests, install Chromium via Playwright:

```bash
uv run playwright install chromium
```

---

## Verification & Quality Standards

Before opening a pull request, run the full verification suite locally:

```bash
# 1. Lint & style checks
uv run ruff check src tests

# 2. Strict static type checking across source modules
uv run mypy src/buttress

# 3. Full unit & integration test suite
uv run pytest tests/unit -q

# 4. Playwright E2E UI verification (required for server / static JS / UI changes)
uv run pytest tests/e2e/test_browser_audit.py -v
```

To run the differential parity suite locally against the pinned competitor tools (preferably on Python 3.12):

```bash
python -m pip install -e ".[dev,parity]"
pytest tests/parity -v
```

### Coding Principles
- Keep architectural boundaries clean (for example, `server` must never introduce a cyclic dependency importing `cli`).
- Preserve existing comments, public SDK contracts (`src/buttress/api/`), and deterministic CLI exit codes (`0` success, `1` violations, `2` usage, `3` configuration, `4` analysis incomplete, `5` operational, `130` interrupt).
- Avoid duplicate logic across contract evaluators, CLI commands, and Web UI views; reuse shared helpers.
- Document user-facing CLI, API, or configuration changes in `docs/` and add a concise entry under `[Unreleased]` in `CHANGELOG.md`.
- Never commit local demo artifacts, `.buttress/` caches, `.lock` files, or environment-specific paths.

---

## AI-Assisted Contribution Rules

AI coding assistants and LLMs may be used when contributing to Buttress, provided all of the following rules are strictly honored:

1. **Human Ownership & Comprehension:** Every contributor is fully responsible for every line in their pull request. You must read, understand, and verify all AI-generated code, tests, and documentation before submitting. Do not submit unreviewed bulk diffs.
2. **Evidence-Only Verification:** Only report tests, linters, type checks, or benchmarks as passing if you executed them yourself after your final edit and observed zero failures. Never fabricate or extrapolate tool results.
3. **Minimal, Targeted Scope:** Keep changes tightly scoped to the issue or PR goal. Do not introduce speculative abstractions, unrelated formatting churn, mock/placeholder implementations, or disabled assertions to make failing tests appear green.
4. **Security & Governance Boundaries:** Never bypass security guards (loopback `Host`/`Origin`/CSP checks, path-traversal validations, SHA-256 remediation drift checks) or inject network telemetry into this offline-first codebase.
5. **Prompt / Tool Leakage Hygiene:** Keep source comments, docstrings, commits, and docs clean of internal prompt transcripts or scratch artifacts.
6. **Transparent Disclosure:** Complete the AI-Assisted Contribution Disclosure section in [`.github/pull_request_template.md`](.github/pull_request_template.md) on every pull request.

---

## Pull Request Process

1. Fork or branch from `main` using a descriptive branch name (`fix/...`, `feat/...`, `docs/...`).
2. Add focused unit/integration tests for bug fixes and new capabilities.
3. Ensure `ruff`, `mypy`, and `pytest` pass cleanly and update `CHANGELOG.md` where applicable.
4. Fill out the PR body template in full and link any related GitHub issue (`Fixes #<id>`).

---

## Winter of Code Social (WOCS) 2026

Buttress is participating in **Winter of Code Social (WOCS) 2026** and welcomes registered contributors.

- **Registration:** https://woc.codesocial.tech
- **Leaderboard:** https://woc.codesocial.tech/leaderboard

Each subsection below notes whether a guideline is an **official WOCS requirement** or a **Buttress-specific workflow rule**.

### Finding an Issue

*Buttress workflow:*

- Browse open issues labelled `wocs` on GitHub.
- Choose an issue matching your experience.
- Comment on the issue to request assignment.
- Wait for maintainer or mentor approval before starting.
- Avoid working on already assigned issues without permission.

### Difficulty Levels and Points

*Official WOCS requirement:*

| Label | Difficulty | Points |
| --- | --- | --- |
| `level 1` | Beginner | 2 |
| `level 2` | Intermediate | 5 |
| `level 3` | Advanced | 11 |

Difficulty levels are assigned by project admins or mentors based on the actual contribution. Contributors cannot independently decide their final level.

### Contribution Workflow

*Buttress workflow (incorporating official WOCS steps):*

Follow [Development Setup](#development-setup) to prepare your local environment before implementing changes.

1. Register for WOCS at https://woc.codesocial.tech.
2. Find an available labelled issue (`wocs`).
3. Comment on the issue to request assignment.
4. Wait for maintainer or mentor approval.
5. Fork the repository and create a descriptive branch from `main`.
6. Implement the changes and relevant tests.
7. Follow the existing [Verification & Quality Standards](#verification--quality-standards).
8. Open a pull request using [`.github/pull_request_template.md`](.github/pull_request_template.md) (see [Pull Request Process](#pull-request-process)).
9. Link the issue using `Fixes #<issue-number>`.
10. Address maintainer review feedback.
11. Wait for approval and merge.

### PR Labels and Points

*Official WOCS requirement:*

- Contributors must be registered for WOCS.
- Every eligible PR requires the `wocs` label.
- Every eligible PR requires exactly one of: `level 1`, `level 2`, or `level 3`.
- Project admins or mentors assign the final level.
- Labels must be applied before merging.
- Issue labels do not automatically transfer to PRs.
- Only eligible merged PRs count toward points.
- Difficulty levels cannot be changed after merging according to WOCS rules.

### AI Usage

*Buttress policy:*

WOCS contributors must follow the same [AI-Assisted Contribution Rules](#ai-assisted-contribution-rules) as every other Buttress contributor.

### Communication

*Buttress workflow:*

- Use GitHub issues for implementation discussions.
- Use the official Buttress project forum on the Code Social Discord for WOCS questions and coordination.
- Keep discussions public where practical.
- Avoid unnecessary or duplicate issues and PRs.

## Contributors

First-time contributors should add their GitHub username and profile link to [CONTRIBUTORS.md](CONTRIBUTORS.md) when submitting their first pull request.

- Keep the repository owner (`v3ravani`) at the top of the list.
- List all other contributors in alphabetical order by GitHub username (case-insensitive).
- Only add your own entry if it is not already present.
- Never edit, replace, rename, or remove another contributor's entry.
- Do not modify existing contributors' usernames or profile links.
- Avoid duplicate entries.

## Support Buttress

If you find Buttress useful or enjoyed contributing, consider giving the [Buttress GitHub repository](https://github.com/v3ravani/buttress) a star — it helps others discover the project. Completely optional, and thank you for being part of the community!
