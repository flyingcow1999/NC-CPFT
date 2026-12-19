# NC-CPFT

The North Carolina Chinese American Community Pickleball Friendship Tournament is a proof of concept for reading and eventually updating relational data through the existing TablDA REST API from an independently designed website.

## Objectives and architecture

First validate single-table retrieval on B, related records on D and nested relationships on E. Later evaluate authorized updates and document a repeatable process for other TablDA users.

Use responsive HTML5, CSS3 and vanilla JavaScript with native fetch() and JSON. TablDA remains the backend and owns calculated results. Git and GitHub are planned for version control and GitHub Pages for static hosting.

## Planned pages

| Public | Authenticated |
|---|---|
| A — Tournament Overview | G — Team Portal |
| B — Group Standings | H — Lineup Submission |
| C — Match Schedule | I — Score Entry |
| D — Team Details | J — Volunteer Portal |
| E — Match Details | K — Organizer Dashboard |
| F — Knockout Bracket | L — Results Management |

## Repository guide

- AGENTS.md sets working rules. PLAN.md tracks milestones and CHANGELOG.md records changes.
- docs/ contains API, schema, relationships, rules, access, design, tests, gaps and prompt history. Start with the [reference index](docs/REFERENCE_INDEX.md). Review tracked sources for confidentiality before any push. Publish only inspected, approved files from public/.
- public/ holds the visitor-facing entry point and future css/, js/ and assets/.
- tests/ reserves space for test files. .github/workflows/ is reserved for approved automation.
- .gitignore excludes common local and sensitive files.

## Development workflow

1. Review [working instructions](AGENTS.md) and the [approved scope](PLAN.md). Map official specifications and application schema to page requirements.
2. Implement one approved phase with test data. Compare returned records and formula results with TablDA.
3. Run [acceptance tests](docs/TEST_CASES.md), record gaps and update the plan and change log. Obtain separate deployment approval.

## Status

Phase 1 source review is documented. The website remains a placeholder. Open public/index.html directly in a browser for the offline placeholder. No installation is required. The December REST guide and database snapshot are indexed. [CORS and anonymous access](docs/API_GAP_ANALYSIS.md) block direct public API integration as documented. Runtime verification awaits approved test access.
