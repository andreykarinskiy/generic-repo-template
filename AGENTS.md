# AGENTS

This project follows the generic-repo-template conventions.

## Tools

- **Taskfile** (go-task) — task automation
- **Pre-commit** — git hooks (lint, format, commit message validation)
- **Commitizen** — Conventional Commits enforcement and version management
- **Copier** — template-based project initialization

## Conventions

- **Trunk-based development** — work in short-lived feature branches, merge to master/main via PR
- **Conventional Commits** — follow https://www.conventionalcommits.org/en/v1.0.0/
- **SemVer** — version stored in `version.json`, managed via commitizen

## Taskfile tasks

| Task | Description |
|------|-------------|
| `task init` | Initialize after clone (install hooks + deps) |
| `task install` | Install project dependencies |
| `task lint` | Run linters |
| `task build` | Build the project |
| `task test` | Run tests |
| `task release:start` | Start a release (bump version) |

## Versioning

- Version is stored in `version.json` — `{"version": "0.1.0"}`
- **Commitizen** (`.cz.toml`) manages version bumps via Conventional Commits
- `task release:start` runs `cz bump --yes` to:
  - Determine the next SemVer version from commit history
  - Update `version.json`
  - Create a version tag (`v*`)
- CI generates `CHANGELOG.md` and creates a GitHub Release on tag push

## CI/CD

- **CI** (`.github/workflows/ci.yml`) — runs lint + build on PR and push to master/main
- **Release** (`.github/workflows/release.yml`) — creates a GitHub Release on `v*` tags

## Directory structure

```
.
├── src/              # Source code
├── tests/            # Test suite
├── docs/             # Documentation
├── Taskfile.yml      # go-task automation
├── version.json      # SemVer version
└── .github/          # CI/CD workflows
```
