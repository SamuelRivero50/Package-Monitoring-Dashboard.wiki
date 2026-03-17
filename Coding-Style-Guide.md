# Programming Style Guide

This document defines the formatting and code quality standards for the PackTrack frontend. All contributors must follow these rules before every commit.

---

## Tools

- **Formatter** — automatically formats indentation, quotes, semicolons, and line length.
- **ESLint** — catches errors, bad practices, and incorrect typing.

Both are pre-configured in the project root.

---

## Formatter

```bash
npm run format
```

---

## ESLint

```bash
npm run lint
```

Runs `oxlint` first, then `eslint` in sequence.

---

## Before Every Commit

```bash
npm run format
npm run lint
```

Code that does not pass both must be corrected before pushing.
