@../github-private/AGENTS.md

# theholocron/.github — agent operating contract

`CLAUDE.md` is a symlink to this file, so Claude, Codex, and every other agent
read the same rules. Put durable, repo-wide agent guidance here.

> **Local path:** `~/Code/theholocron/.github-repo/`
> **GitHub repo:** `theholocron/.github`

## What this repo is

Org-level community health files for the `theholocron` org (issue templates, CODEOWNERS, labeler, contributing and
security policy, the org profile). It no longer hosts reusable workflows, composite actions or workflow starters:
those live in `theholocron/holocron` and are called at `@ci-v1` (holocron#2923 deleted the frozen copies here).
Do not add a reusable workflow or action to this repo.

## What is hand-maintained here

Everything in this repo is hand-maintained.

| Path                               | Owned here? | Source                                                                                                       |
| ---------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------ |
| `.github/ISSUE_TEMPLATE/`          | Yes         | Hand-maintained here                                                                                         |
| `.github/pull_request_template.md` | Yes         | Hand-maintained here                                                                                         |
| `.github/CODEOWNERS`               | Yes         | Hand-maintained here                                                                                         |
| `.github/labeler.yml`              | Yes         | Hand-maintained here                                                                                         |
| `.github/dependabot.yml`           | Yes         | Hand-maintained here                                                                                         |
| `.github/CONTRIBUTING.md`          | Yes         | Hand-maintained here                                                                                         |
| `.github/CODE_OF_CONDUCT.md`       | Yes         | Hand-maintained here                                                                                         |
| `.github/SECURITY.md`              | Yes         | Hand-maintained here                                                                                         |
| `.github/GOVERNANCE.md`            | Yes         | Hand-maintained here                                                                                         |
| `.github/SUPPORT.md`               | Yes         | Hand-maintained here                                                                                         |
| `.github/FUNDING.yml`              | Yes         | Hand-maintained here                                                                                         |
| `profile/`                         | Yes         | Hand-maintained here                                                                                         |
| `.alexignore`                      | Yes         | Hand-maintained here                                                                                         |
| `.alexrc.json`                     | Yes         | Hand-maintained here — keep in sync with org standard; no `package.json` so `holocron setup` cannot run here |
| `.editorconfig`                    | Yes         | Hand-maintained here                                                                                         |
| `.editorconfig-checker.json`       | Yes         | Hand-maintained here — keep in sync with org standard; no `package.json` so `holocron setup` cannot run here |
| `.gitattributes`                   | Yes         | Hand-maintained here                                                                                         |
| `.gitignore`                       | Yes         | Hand-maintained here                                                                                         |
| `AGENTS.md`                        | Yes         | Hand-maintained here                                                                                         |
| `holocron.config.json`             | Yes         | Hand-maintained here                                                                                         |
| `LICENSE`                          | Yes         | Hand-maintained here                                                                                         |
| `README.md`                        | Yes         | Hand-maintained here                                                                                         |
| `yamllint.config.yml`              | Yes         | Hand-maintained here                                                                                         |
| `.github/workflows/tag.yml`        | Yes         | Release Please for this repo's own releases; it calls no file hosted here                                    |

## `holocron.config.json`

This repo uses `holocron.config.json` (not `.ts`) because it has no
`package.json` — `@theholocron/cli` cannot be resolved at runtime without one.
This repo's config uses `"preset": "balanced"` because it has no test or build
workflows of its own.

## Workflow

- Conventional Commit types for this repo: `ci:` for workflow changes, `docs:`
  for community health files, `chore:` for maintenance.

## Quality

- No test suite in this repo (no code logic to test).
- `pnpm lint` runs `yamllint` on workflow files.
- Branch protection on `main` requires the PR to pass CI before merge.

## Releases

This repo has no npm publish step; `tag.yml` cuts its tags and releases.

Community health files (CONTRIBUTING, CODE_OF_CONDUCT, etc.) are picked up
by GitHub automatically from the org's `.github` repo — no deploy step needed.
