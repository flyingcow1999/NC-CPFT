# Acceptance tests

All functional cases are pending approval and unrun. Use sanitized test records with known expected results. Record environment, date, expected and actual values, outcome and sanitized evidence. Never write production data.

| Case | Action | Expected result |
|---|---|---|
| Single-table retrieval | Load B with a known Teams dataset | Displayed teams match the source |
| Related-table retrieval | Open D for a team appearing in both roles | All and only its matches appear once |
| Multi-level relationships | Open E for group and knockout examples | Five categories per match, with the correct games under each |
| Calculated fields | Compare rankings and point differences including zero, null and empty values | Source results and value distinctions survive display |
| Filtering and pagination | Apply documented AND/OR filters and traverse all pages in a stable order | Expected records appear once with no omissions |
| Responsive display | Inspect narrow phone and desktop widths | Text remains readable and controls accessible without clipping |
| Error handling | Simulate empty results, network failure and malformed JSON | Empty and failure states are distinct and expose no secrets |
| Authentication | Exercise approved sign-in, sign-out and expiration cases | Protected access ends when authorization expires |
| Unauthorized access prevention | Use approved test identities outside their record and field permissions | Backend denies protected reads and writes without disclosing data or changing records |
| Data updates | After approval, submit valid and invalid scores and read back test records | Only authorized valid updates persist |
| GitHub Pages deployment | After approval, check hosted links, assets and artifact manifest | Relative paths resolve and only visitor files are published |

## Phase 0 verification

2026-12-15 — Passed local checks for 22 Git-visible files, representative ignore patterns, 12 page sections, 10 phases, balanced HTML tags, viewport and fluid sizing declarations, and absence of external assets or scripts. Browser rendering and API behavior remain untested.
