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

## Rule-based acceptance scenarios

Trace R1–R10 to [the PDF sections and workbook rows](BUSINESS_RULES.md). Use approved synthetic fixtures and compare against independently confirmed TablDA outputs. These are planned tests, including manual procedure reviews where the schema lacks support. No functional tests run. Protected actions require approval and a test environment.

| ID / pages | Fixture or action | Expected evidence |
|---|---|---|
| R1 A D G H | Review roster with duplicate player across teams and uniform instructions | One team per player, same-color team clothing. Respect player choice across affiliations without origin or residence checks |
| R1 A G K | Compare a second team, a joint team and an unaffiliated player | Require committee approval for the second team, describe joint teams as discouraged and offer committee placement guidance |
| R2 A B C K | Load completed two-group schedule and switch groups | Seven teams each, six fixtures and one bye each over seven rounds, 21 distinct pairings per group on Nov 14, four qualifiers each |
| R3 C F K L | Supply known ranks different from draw numbers | Nov 15 QFs pair A1/B4, B2/A3, B1/A4, A2/B3. First two winners in this list meet, last two meet. Winners play final, losers play for third |
| R4 D E I | Home wins first three, Guest wins last two. Reverse sides | Still incomplete at 3–0. Final 3–2 or 2–3 with Home WD +1 or −1 respectively and opposite Guest WD. Reject 5–2 as an ordinary final |
| R4 I L | Record approved in-play individual forfeits at both stages | Group 0–1 with 0–15, knockout 0–2 with 0–11 scores. Verify exceptional storage with committee |
| R4–R5 E I J | Review match procedure | Paddle spin determines choice of end, other side serves. Assigned courts and balls, one one-minute timeout per side per game |
| R5 E I | Compare group final candidates 15–13, 15–14, 16–14, 20–19, 21–19 | Only 15–13, 16–14 and 20–19 are valid ordinary finals. Switch at 8 without rest, no deuce switch |
| R5 E I | Compare knockout 11–9, 11–10, 12–10, 15–14, 16–14 and series 2–0 versus 2–1 | Only 11–9, 12–10 and 15–14 valid. No played third game after 2–0. Switch after games one and two and at 6 in game three, no deuce switch |
| R5 B D | Review a team with home and guest group matches and a knockout match | Returned WD and PD totals and splits exclude knockout play. WD reflects individual match results and PD includes all group-stage games |
| R5 B D E | Compare 15–12 game with source differences and aggregates | Returned PD is +3 Home and −3 Guest. Verify individual and team aggregate scope separately from WD |
| R6 G H | Submit five paired categories, duplicate one player, try editing after submission | Only eligible distinct pairs in matching categories. Confirm simultaneous pre-start handoff and immutable submission |
| R6 H I K L | Injury after event starts | No in-event replacement. Committee resolves actual score or retirement. Eligible replacement possible next team match |
| R7 B D | Both Teams win fields return 4 | Display W as 4 once. Flag unequal values during testing |
| R7 B D L | Tie two teams on wins with head-to-head winner behind on differential | Head-to-head winner leads regardless of sketch points |
| R7 B K L | Tie three on team wins, vary one criterion at a time | Compare individual wins, then individual differential, then mutual differential, then recorded draw. Confirm tie subset handling before sign-off |
| R7 B K L | Compare committee retention and uniform loss decisions | Only approved treatment appears, either retained results or 0–5 losses |
| R8 G I J K L | Escalate disputed call and possible misconduct | Players, leaders, committee in sequence. Chief referee coordinates only. Committee ruling final, disqualification discretionary |
| R9 C G H J K | Review arrival at −10 minutes, absence at +10 and all five absent | Confirm lineup early. Missing event lost at threshold. Entire team loss requires decision. Vacate court immediately |
| R10 A B C F K L | Include A/B exhibition after official matches | Confirm leader/captain selections and adjustable nominations. Five finals-format events, no impact on official rankings or medals |
| Access A–L | Inspect approved anonymous payloads and test protected role boundaries | No password, signature or unauthorized contact data. Backend denies unauthorized reads, locked changes and unassigned writes |
| Design A–F | Check phone and desktop with long names, filters, byes, unresolved slots and three games | Controls usable, reset restores all, labels stay associated with scores and sides. Unplayed differs from zero |

## Phase 1 document checks

2026-12-16 — Source inventory includes one workbook, four PDF pages and seven PNGs. Compare workbook labels and descriptions row by row, check page coverage and document links, and verify source checksums. API and browser checks remain pending.

## Team formation review · 2026-12-16

Passed document review against both pages of 组队指导意见 (§§I–VI). R1 distinguishes recommendations from second-team approval. No numeric roster limits found. UI and backend cases remain untested.

## WD and PD review · 2026-12-16

Checked workbook rows 15–20, 54–55, 65–66, 90, 98 and 120–121. Team Matches confirms both definitions. Rechecked all 121 field names and descriptions against the revised workbook. The WD and PD revision changed descriptions 15–20. Home and guest labels now agree with their descriptions. Backend aggregates remain untested.

## Team wins review · 2026-12-16

The subsequent revision changed only row 14, confirming equality with row 9. All 121 field names and descriptions match the workbook. API values and stage scope remain unverified.

## Sponsor cover review · 2026-12-16

Verified that the design notes use the owner-corrected address of 2623 Sanderford Rd, Raleigh, NC 27610. Compared the banner copy, sponsor roles and dates in [the design notes](WEBSITE_DESIGN.md#official-event-details-and-branding) with [the cover](reference/赞助商视频封面.png). The dates match R2–R3. Local zoneinfo returned EST (UTC−05:00) for America/New_York on both dates. The cover does not print a zone. API time encoding and page rendering remain untested.

For A, verify both titles and sponsor credits against the cover on desktop and mobile. For A, C and E, check that the same fixture shows the same labeled Eastern time even on a device set to another zone.

## 2026-12-17 reference verification

Passed local inventory and preservation checks. All 16 paths appear once in the [index](REFERENCE_INDEX.md), including two empty placeholders. Checksums matched before and after review. Extracted four rules pages and two formation pages, inspected eight PNG previews and read 122 workbook rows including headers. Checked workbook shared strings against the dictionary. Parsed OpenAPI 3.1 (137 paths, 49 schemas) and compared coverage with the guide. Local Markdown file targets resolved. No reference files found under public/. No deployment workflow or artifact to verify. Exclude hidden metadata such as .DS_Store from future releases.

Pending approved test access per [gap analysis](API_GAP_ANALYSIS.md):

- Verify preflight and actual responses from each origin. Check anonymous and role-scoped list, metadata and direct-row payloads for restricted values including mirrors. Stop if exposed. Verify 401, logout, 403, 422, 429, server failures, redirects and empty 200 responses.
- Compare all six table definitions to the snapshot. Exercise multi-page B with mixed stages, partial ranks and stable version, D with both roles and duplicate names, E with mismatched parents and an unused third game. Preserve null, empty text, zero and absent keys independently.
- Validate counts and bracket codes against organizer decisions. Check stored stage variants and separate match and game statuses. After separate write approval, test lineup locks, out-of-scope denials, stale updates, ignored keys and recalculation through Teams.

## 2026-12-17 proposed plan review

Checked the B/D/E field references in [PLAN.md](../PLAN.md) against their respective snapshot tables (§4.1–4.5). All matched. Confirmed the four table, field, query and single-row method/path combinations in generated OpenAPI and checked local plan link targets. Git whitespace checks passed. These are documentation checks only. No browser, TablDA or hosting tests ran.

## 2026-12-17 initialization recheck after Prompt 1

Passed local checks for required paths and placeholders, ten numbered phases with tasks and acceptance criteria, local documentation targets, representative ignore rules, 16 reference checksums and Git whitespace. Static inspection found responsive CSS and no script or external request in public/index.html. No browser rendering, deployment or API tests performed.
