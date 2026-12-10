# KnotesNeo: design

## Data flow

```mermaid
flowchart TD
    C[src/data/departments/*.ts] --> V[validate-data.mjs]
    C --> L[check-links.mjs, weekly]
    L --> S[(link-status.json)]
    L --> H[(link-history.json)]
    C --> B[next build]
    S --> B
    H --> B
    B --> O[(static site in out/)]
```

## Parts

| Path | Responsibility |
|---|---|
| `src/data/` | departments, contributors and their types |
| `src/data/generated/` | link verdicts, history and the dates subjects were added |
| `src/lib/` | lookups, search, link health, rot history and local preferences |
| `src/components/` | shared interface pieces |
| `src/app/` | routes, prerendered at build time |
| `scripts/` | validation, link checking, icons and What's New dates |
| `tests/` | Vitest tests of the logic |

## Link verdicts

An anonymous request cannot tell a restricted Drive folder from a deleted one by its sign-in
page. Such links are recorded as `needs-auth` and shown as healthy. Only a hard 404 counts as
gone, so the published count of dead links is a lower bound.

## Decisions and trade-offs

- Catalogue as TypeScript files: reviewable in pull requests and type-checked, but each change
  needs a build.
- Static export: free to host and works offline, but nothing can be stored on a server.
- History is committed to the repository by the weekly job, so it needs no database.
