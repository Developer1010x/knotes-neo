# KnotesNeo: requirements

This document describes what the site and its tools do.

## Purpose

To keep RVCE study material findable by department, year and semester, and to measure and show
which links have stopped working.

## Users

- A student looking for notes, lab material or question papers.
- A contributor adding or reporting a link, who may not be a programmer.
- A maintainer reviewing contributions.

## Functional requirements

| ID | The project must | Where |
|---|---|---|
| F1 | let visitors browse by department, year, semester and subject | `src/app/` |
| F2 | search subjects and notes, and filter by material type | `src/lib/searchIndex.ts` |
| F3 | mark broken links and list subjects with nothing working | `src/lib/linkHealth.ts`, `/gaps` |
| F4 | show how link rot changes over time | `src/lib/linkRot.ts`, `/rot` |
| F5 | check every link weekly and record the result | `scripts/check-links.mjs`, `link-check.yml` |
| F6 | keep bookmarks and progress on the visitor's device, with no account | `src/lib/prefs.ts` |
| F7 | work offline for pages already visited | `public/sw.js` |
| F8 | validate catalogue changes and explain errors in plain words | `scripts/validate-data.mjs` |

## Non-functional requirements

| ID | Requirement | How it is checked |
|---|---|---|
| N1 | The site is static files with no server or database | `output: "export"` |
| N2 | A Drive sign-in page is never counted as a dead link | `scripts/check-links.mjs` |
| N3 | Pull requests are validated, type-checked, linted, tested and built | `ci.yml` |
| N4 | The site works under any base path | `deploy.yml` reads it from GitHub Pages |

## Environment

Node.js 20 (as used in CI) and npm.

## Out of scope

- Hosting files: the catalogue only links to them.
- User accounts and server-side storage.
