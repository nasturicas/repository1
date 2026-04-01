# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**repository1** is a starter repository currently in its initial state. It contains only a README and LICENSE (GPL v3). No application code, framework, or tooling has been set up yet.

## Current State

- **Language/Framework**: Not yet determined
- **Dependencies**: None
- **Build system**: None
- **Tests**: None
- **CI/CD**: None

## Git Workflow

- **Main branch**: `master`
- **Development**: Create feature branches off `master`
- **Commits**: Write clear, descriptive commit messages summarizing the "why" not just the "what"
- Push branches with `git push -u origin <branch-name>`

## Conventions to Follow

Until a tech stack is established, follow these general principles:

- Keep the repository clean — do not commit build artifacts, secrets, or editor config files
- Add a `.gitignore` appropriate to the chosen language/framework before adding source files
- Update this `CLAUDE.md` when the tech stack, build process, or conventions are established
- Update `README.md` with setup and usage instructions as the project grows

## When Tech Stack Is Added

Once development begins, update this file with:

1. **Build commands** — how to install dependencies and build the project
2. **Test commands** — how to run tests and what coverage is expected
3. **Lint/format commands** — tools and how to run them
4. **Environment setup** — required env vars, `.env.example`, etc.
5. **Directory structure** — what lives where and why
6. **Key conventions** — naming, code style, architectural patterns

## License

This project is licensed under the GNU General Public License v3. See `LICENSE` for details.
