# Backend Coding Style Guide

## Tools

The backend uses two tools to enforce code quality and consistency:

### Formatter

Automatically structures the code (indentation, quote style, semicolons, line length, spacing) so the team avoids manual style decisions and formatting conflicts.

### ESLint

Static code analysis that detects syntax errors, potential bugs, unused variables, bad practices, and project-specific rule violations. The backend uses a single ESLint pass.

## Formatter Usage

All commands must be run from inside the `backend/` folder:

```bash
cd backend
npm run format
```

Runs Prettier across `src/**/*.ts` and automatically fixes style issues.

## Linting Usage

```bash
cd backend
npm run lint
```

Runs ESLint with `--fix` across `{src,apps,libs}/**/*.ts`.

## Before Every Commit

You must run the following commands before committing:

```bash
cd backend
npm run format
npm run lint
```

## Rules

- Code must pass both tools without errors.
- Warnings should be resolved whenever possible.
- Do not bypass or disable rules unless strictly necessary and justified.
- Any disabled rule must include a comment explaining why.

## Goal

These rules are designed to:

- Maintain a clean and consistent codebase
- Reduce bugs and unexpected behavior
- Improve collaboration between developers
- Make the code easier to read, review, and scale
