# Backend Coding Style Guide

## Tools

The backend uses two main tools to enforce code quality and consistency:

### Formatter

The formatter is responsible for automatically structuring the code. It ensures a consistent style across the entire backend without manual effort.

It handles:

- Indentation (spaces/tabs)
- Quote style (single vs double quotes)
- Semicolons
- Line length and wrapping
- Spacing between elements

This removes subjective style decisions and avoids formatting conflicts between contributors.

### ESLint

ESLint is a static code analysis tool used to detect problems in the code.

It helps identify:

- Syntax errors
- Potential bugs
- Bad practices
- Unused variables
- Incorrect or inconsistent patterns
- Violations of project-specific rules

The backend uses a single ESLint pass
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
