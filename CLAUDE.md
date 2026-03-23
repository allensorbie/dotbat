# CLAUDE.md

This file provides guidance for AI assistants working in the `dotbat` repository.

## Repository Overview

**dotbat** is a project by Allen Sorbie. The repository is in its earliest stage — currently containing only a `README.md`. As the codebase grows, this file should be updated to reflect actual structure, tooling, and conventions.

## Current State

- Single file: `README.md` (contains only the project title)
- One commit: initial commit
- Default branch: `main` (remote), `master` (local default)

## Git Workflow

- Development branches follow the pattern: `claude/<description>-<id>`
- Push using: `git push -u origin <branch-name>`
- Never push directly to `main`/`master` without explicit instruction

## Conventions to Follow

Since no code exists yet, apply these defaults when implementing features:

- Write clean, minimal code — avoid over-engineering
- Add comments only where logic is non-obvious
- Prefer editing existing files over creating new ones
- Do not add error handling for scenarios that cannot occur

## Updating This File

This CLAUDE.md should be updated whenever:

1. A build system or package manager is introduced (document how to build/test/run)
2. A language or framework is chosen (document key conventions)
3. A directory structure is established (document what lives where)
4. Linting, formatting, or CI tooling is added (document commands)
