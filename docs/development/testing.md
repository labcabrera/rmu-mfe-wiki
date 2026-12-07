# Testing

This document describes how rmu-mfe-wiki is verified and how to run its checks. It is intended for developers working on the project.

## Strategy

The logic of the project is small and pure: reading the header of a guide, building the index, telling whether a translation is outdated, and resolving links, images and the language of a page. Those modules have unit tests. The pages only compose them with components of rmu-react-shared-lib, which has the tests of the Markdown renderer, and are not tested here.

The content has a check of its own: every translation must come from the current version of its Spanish page.

The rest is static: the linter and the type checker, and that the production bundle builds. Behaviour is checked by hand in the browser, through the gateway of rmu-platform, with the dev server taking the place of the container.

## Test types

| Type | Scope | Location | Tooling |
| --- | --- | --- | --- |
| Unit | Header parsing, content hash, index of the wiki, translation status, link, image and language resolution | `src/**/*.test.ts` | Vitest, in the Node environment |
| Content check | Translations that are outdated, have no `source` or have no Spanish page | `scripts/check-translations.ts`, over `content/` | Node.js |
| Static analysis | Lint rules, including that every visible text is translated | `src/` | ESLint |
| Type check | The whole source, against the types of the shared library | `src/` | TypeScript |

## Running the tests

| Command | What it runs |
| --- | --- |
| `pnpm test` | The unit tests, once. |
| `make check-translations` | The content check. It prints the hash of every Spanish page and fails on a problem. |
| `pnpm run lint` | ESLint over `src`. It must report no errors. |
| `pnpm exec tsc --noEmit` | The type check. There is no script for it in `package.json`. |
| `pnpm run build` | The production bundle. |

The CI workflow runs the five of them, in this order: lint, type check, unit tests, content check and build. The Makefile has no target that runs them together.

## Test data

The unit tests build their guides in the test itself, as short strings. There is no `testdata/` directory. The content check reads the real files of `content/`. Manual checks need no data: the wiki shows the same pages to everyone.

## Quality criteria

The build fails on any lint error, on a type error, on a failing test, on a translation problem and when the bundle does not build. Lint warnings do not fail it. No coverage threshold applies.
