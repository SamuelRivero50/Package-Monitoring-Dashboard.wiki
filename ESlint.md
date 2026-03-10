## Linting  

  This project uses **ESLint** + **oxlint** for linting Vue/TypeScript files.   
   
  **Run all linters with auto-fix:**                                            
  ```bash         
  npm run lint
  This runs two linters in sequence:
  1. oxlint . --fix — fast Rust-based linter for common rules
  2. eslint . --fix --cache — covers Vue, TypeScript, Vitest, and Playwright
  rules

  Rules enforced:
  - No any types in TypeScript (@typescript-eslint/no-explicit-any: error)
  - Vue essential rules (eslint-plugin-vue)
  - TypeScript recommended rules (@vue/eslint-config-typescript)
  - Test-specific rules for Vitest (src/**/__tests__/*) and Playwright (e2e/**)

  Scope: *.vue, *.ts, *.mts, *.tsx — excludes dist/, dist-ssr/, coverage/.
  ```
