# CLAUDE.md

This file provides guidance for AI assistants (including Claude) working on this repository.

## Repository Overview

- **Repository**: Base
- **Owner**: ankitgarg3393
- **Status**: Newly initialized — no application code, build system, or CI/CD configured yet

## Project Structure

```
Base/
├── CLAUDE.md          # AI assistant guidance (this file)
└── .git/              # Git version control
```

> **Note**: This repository is in its initial state. Update this section as the project structure evolves.

## Development Workflow

### Branching

- Feature branches should follow the naming convention used by the team
- Always work on the designated feature branch, not directly on `main`
- Commit frequently with clear, descriptive messages

### Commits

- Write concise commit messages that explain **why** the change was made, not just what changed
- Use imperative mood in commit subjects (e.g., "Add feature" not "Added feature")
- Keep commits focused — one logical change per commit

### Code Review

- All changes should go through pull requests before merging to `main`
- PRs should include a summary of changes and a test plan

## Conventions

### General

- Keep code simple and readable; avoid over-engineering
- Follow the principle of least surprise in naming and API design
- Delete unused code rather than commenting it out
- Prefer explicit over implicit behavior

### When Adding a New Technology/Framework

When the first application code is added, update this file with:

1. **Language and runtime versions** (e.g., Node.js 20, Python 3.12)
2. **Package manager** (e.g., npm, yarn, pip, cargo)
3. **Build commands** (e.g., `npm run build`, `make`)
4. **Test commands** (e.g., `npm test`, `pytest`)
5. **Lint/format commands** (e.g., `npm run lint`, `ruff check`)
6. **Key dependencies and their purposes**
7. **Architecture decisions and patterns used**
8. **Directory structure conventions**

## Common Commands

> To be populated once the project tooling is established.

```bash
# Build
# <add build command>

# Test
# <add test command>

# Lint
# <add lint command>

# Format
# <add format command>
```

## AI Assistant Guidelines

- **Read before writing**: Always read existing files before modifying them
- **Minimize changes**: Only change what is necessary to accomplish the task
- **No unnecessary files**: Do not create files unless they are required
- **Respect existing patterns**: When code exists, follow its established conventions
- **Security first**: Never introduce secrets, credentials, or security vulnerabilities
- **Update this file**: When significant project structure or tooling changes are made, keep this document current
