# Standards routing

Shared by `prospect-standards-implement`, `prospect-standards-review`, and `prospect-standards-migrate`. It decides **which** `CODE-STANDARD/` documents a changed file needs. It never replaces them: read each routed document in full, and the current original text wins over any summary here.

## Always (once per task)

1. `AGENTS.md`.
2. `CODE-STANDARD/INDEX.md`, including its Quick Mandatory Rules checklist. If INDEX lists a document this table does not mention, route it by its description.
3. `CODE-STANDARD/ai-development-workflow.md` and `CODE-STANDARD/testing-validation.md`, for workflow, validation order, and reporting.

## By file type (per changed file)

| Changed file | Read in full |
| --- | --- |
| UI `*.component.ts`, directive, pipe | `angular-v22-standalone.md`, `typescript-class-standards.md`, `clean-code-guidelines.md`, `jsdoc-documentation.md`, `reusable-code-and-barrels.md`, `project-structure-migration.md` (when adding or moving a component) |
| UI service, interceptor, guard, resolver, util, model, constant, barrel `*.ts` | `typescript-class-standards.md`, `clean-code-guidelines.md`, `jsdoc-documentation.md`, `reusable-code-and-barrels.md` |
| UI `*.html` template | `html-template-architecture.md`, `tailwind-scss-bem.md`, plus `angular-v22-standalone.md` for control flow and forms |
| UI `*.scss` | `tailwind-scss-bem.md` |
| UI `*.spec.ts` | `testing-validation.md`, `typescript-class-standards.md` |
| UI `*.svg` or asset | `svg-icon-standards.md` |
| Express BFF `src/server/**` | `typescript-class-standards.md`, `clean-code-guidelines.md`, `jsdoc-documentation.md`, `security-and-secrets.md` |
| FastAPI `prospect-analyzer-core/**` | `backend-fastapi.md`, `security-and-secrets.md`, `testing-validation.md` |
| Config, Terraform, Docker, env files | `security-and-secrets.md`, `ai-development-workflow.md` |

## By content trigger (add when the change touches it)

| The change contains | Also read in full |
| --- | --- |
| Repeatable async work, request/response handoff, loading or error state | `async-race-prevention.md` (and the `withLoading` section of `angular-v22-standalone.md`) |
| HTTP query parameters or a list/filter API call | `query-builder-standards.md` |
| Any icon, `<app-svg-icon>`, sprite, or SVG markup | `svg-icon-standards.md` |
| A form, a `FormControl`, or a third-party CVA control | `angular-v22-standalone.md` sections on Signal Forms and typed forms |
| New pure parser, formatter, validator, or normalizer | `reusable-code-and-barrels.md` |
| New or moved component, or component migration | `project-structure-migration.md` |
| User-facing copy, button or table configuration | `html-template-architecture.md` (constants section) |
| Auth, tokens, logging, external calls, user input | `security-and-secrets.md` |

## Rules for using this map

- **Routing is per file.** Classify each file before editing it, as `AGENTS.md` requires, and route again when the changed-file set grows.
- **When unsure, read the document.** A false skip costs more than a false read. Do not skip a routed document because the change "looks small".
- **A document that is not routed need not be read**, but say so in the report (`not applicable: <reason>`) so the omission is visible.
- **Machine-checked rules still need the document.** `check-angular22-standards.mjs` and ESLint cover only selected TS/HTML/SVG patterns and never SCSS. They are a safety net, not a substitute for reading the routed documents.
- **Do not read all 16 documents by default.** Reading unrouted documents spends context and dilutes the rules that matter for the file at hand.
