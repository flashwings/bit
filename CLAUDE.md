# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Repository:** `flashwings/bit`
**Status:** Bootstrapped — no application code exists yet. The repository contains only a `.gitkeep` placeholder.

Update this file as soon as the project's purpose, stack, and structure are established.

## Branch & Git Workflow

- **Default branch:** `master`
- **Feature work:** Create branches off `master` using the pattern `claude/<short-description>` for AI-driven work, or `feat/<short-description>` for human-initiated features.
- Always push to the designated branch; never force-push `master` without explicit user approval.
- Write clear, imperative commit messages (e.g., `Add user authentication module`).
- Do not amend published commits — create new ones instead.

## Development Setup

> This section is a placeholder. Once the project stack is chosen, document:
> - Language / runtime version (e.g., Node 20, Python 3.12, Go 1.22)
> - Dependency installation command (e.g., `npm install`, `pip install -r requirements.txt`)
> - Environment variable requirements (list names, never values)
> - How to start the development server or run the application

## Testing

> Document test commands here once a test framework is in place (e.g., `npm test`, `pytest`, `go test ./...`).

- Always run the full test suite before committing.
- Do not skip hooks (`--no-verify`) without explicit user instruction.

## Project Structure

> Update this tree once files exist. Example skeleton:
>
> ```
> bit/
> ├── src/          # Application source
> ├── tests/        # Test files
> ├── docs/         # Documentation
> └── CLAUDE.md     # This file
> ```

## Code Conventions

> Populate once a language/framework is chosen. Until then, adhere to:

- Prefer editing existing files over creating new ones.
- Do not introduce unused abstractions or premature generalization.
- Write no comments unless the "why" is non-obvious.
- Validate input only at system boundaries (user input, external APIs); trust internal guarantees.
- Never commit secrets, credentials, or `.env` files.

## AI Assistant Guidelines

- **Before implementing:** confirm the task scope with the user if requirements are ambiguous.
- **Risky actions** (deleting files, force-pushing, dropping data) require explicit user confirmation.
- **No CLAUDE.md updates on every task** — only update this file when the project structure or conventions materially change.
- When the codebase grows, update the sections above so this file stays accurate.
- Do not create intermediate planning documents in the repo; keep analysis in conversation context.
