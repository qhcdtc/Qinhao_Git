# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository**: `qhcdtc/Qinhao_Git`
**Status**: Newly initialized — no source files committed yet.

This repository is currently empty. Once project files are added, update this file to reflect the actual codebase structure, stack, and conventions.

---

## Git Conventions

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Claude AI sessions: `claude/<session-id>` (auto-generated)
- Do **not** push directly to `main` or `master` without a pull request.

### Commit Messages
Use clear, imperative commit messages:
```
Add user authentication module
Fix pagination bug in search results
Refactor database connection pool
```

### Workflow
```bash
# Create and switch to a new branch
git checkout -b feature/my-feature

# Stage and commit changes
git add <files>
git commit -m "Descriptive message"

# Push branch to remote
git push -u origin feature/my-feature
```

---

## Development Setup

> **Note**: No project files exist yet. Once the stack is chosen, document setup steps here.

Typical setup steps to document once the project is initialized:
1. Language/runtime version requirements
2. Dependency installation command (e.g., `npm install`, `pip install -r requirements.txt`, `cargo build`)
3. Environment variable configuration (`.env` file, required secrets)
4. Database or service dependencies

---

## Building & Running

> Document build and run commands here once files are added.

```bash
# Example placeholders — replace with actual commands
# npm run build
# npm run dev
# cargo run
# python main.py
```

---

## Testing

> Document how to run tests here once a test framework is set up.

```bash
# Example placeholders — replace with actual commands
# npm test
# cargo test
# pytest
```

- Always run tests before pushing.
- All tests must pass before merging a pull request.

---

## Code Style & Linting

> Document linting and formatting tools once configured.

Common tools to consider:
- **JavaScript/TypeScript**: ESLint + Prettier
- **Python**: Ruff or Black + isort
- **Rust**: `rustfmt` + `clippy`

```bash
# Example placeholders
# npm run lint
# npm run format
# cargo fmt && cargo clippy
```

---

## Project Structure

> Update this section once source files exist.

```
Qinhao_Git/
├── CLAUDE.md          # This file
├── README.md          # Project documentation (add when ready)
└── ...                # Source files to be added
```

---

## Key Conventions for AI Assistants

1. **Read before editing**: Always read a file before modifying it.
2. **Minimal changes**: Only change what is necessary for the task at hand.
3. **No speculative features**: Do not add features, refactors, or abstractions beyond what is requested.
4. **Security**: Never introduce SQL injection, XSS, command injection, or other OWASP vulnerabilities.
5. **No secrets in code**: Never commit API keys, passwords, or tokens.
6. **Branch discipline**: Develop on the designated branch; never push to `main`/`master` directly.
7. **Update this file**: When the project stack or structure changes significantly, update `CLAUDE.md` to reflect the new state.

---

## Remote Configuration

- **Remote URL**: `http://local_proxy@127.0.0.1:39763/git/qhcdtc/Qinhao_Git`
- Push with: `git push -u origin <branch-name>`
- Branch names for Claude sessions must start with `claude/` and match the session ID.
