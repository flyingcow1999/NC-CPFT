# Development plan

Phase 1 document review is approved. API access and implementation await approval. Check tasks when verified. Record results in docs/TEST_CASES.md and significant changes in CHANGELOG.md.

## Phase 0 — Project initialization (completed)

**Objective** — Prepare a local proof of concept.

- [x] Check Git and create the directory tree.
- [x] Write documentation and verify the offline placeholder.

**Deliverables** — Scaffold and project instructions.

**Acceptance criteria** — All requested paths exist and the entry page has no external dependencies.

Phase 0 rechecked on 2026-12-17. See [post-Prompt 1 feedback](docs/NC-CPFT-Prompt%201-Review_2026-12-17_23-34-39_EST.txt).

## Phase 1 — Documentation and REST API review

**Objective** — Establish what the existing API supports.

- [x] Review workbook, rules and team formation PDFs, seven sketches and access requirements.
- [x] Map B, D and E to required capabilities and log gaps.
- [x] Cross-reference rules, schema and acceptance tests.
- [ ] Verify deployment metadata and effective backend permissions in an approved test environment.
- [x] Record official venue and bilingual branding from the sponsor cover and document the venue-local time assumption.
- [x] Confirm WD and PD definitions and group-stage home and guest splits against revised workbook rows 15–20.
- [x] Confirm that Teams rows 9 and 14 represent the same win total.
- [ ] Resolve remaining standings fields, relationship keys and organizer questions.

- [x] 2026-12-17 — Index all three reference trees and map the REST guide, schema snapshot and generated OpenAPI to A–L.
- [ ] Resolve browser CORS, anonymous safe reads and owner identity before live integration.

**Status** — Reference review complete. Connectivity remains unapproved. See docs/REST_API.md and docs/BUSINESS_RULES.md.

**Deliverables** — Annotated specifications and test plan.

**Acceptance criteria** — Each required operation has a source or an explicit open question.

## Proposed validation plan — 2026-12-17

**Decision requested** — Approve the sequence below, beginning with access confirmation. No frontend work or connectivity testing is authorized yet. The objective is to prove that independent HTML pages can retrieve authoritative relational data from the existing TablDA REST API. Phases 5–9 remain future work.

**Hosting verdict** — [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) can serve all HTML5, CSS3 and vanilla JavaScript. TablDA still serves the data. The [REST guide](docs/tablda/01_REST_API.md) §7 reports no API CORS headers and mandatory JWT for all v1 reads. As documented, a Pages-only frontend cannot provide anonymous live B/D/E. Even signed-in browser reads need CORS. No shared login, proxy, backend change or new dependency is proposed.

**Simplest design if access passes** — Three static pages share one native fetch/JSON reader and field mappings. Pass the Teams row ID from B to D and the fixture number from D to E. Use separate filtered reads and group related records by their documented keys. No nested expansion is required. Keep calculations in TablDA. The December 16 review text predates the [technical sources](docs/REFERENCE_INDEX.md). Use the December REST guide over generated OpenAPI for overlapping operations and the [snapshot](docs/tablda/02_DATA_SCHEMA.md) §§2–6, 9 for candidate keys. Deployment behavior remains untested.

### Phase 1A — Establish safe read access

1. Ask TablDA for an enabled nonproduction host, approved browser origins, sanitized fixtures, effective field and row grants, owner confirmation and an existing public read mechanism. See [open questions](docs/API_GAP_ANALYSIS.md). Resolve access before requesting any data.
2. With separate test approval, check OPTIONS and actual JSON responses from the intended origin, including POST, Content-Type and Authorization where applicable. A development origin alone cannot establish Pages compatibility. An authenticated feasibility test, if approved, uses individual test credentials via read-only POST /api/login, GET /api/me and POST /api/logout. The documented JWT defaults to 60 minutes without refresh. Stop on 401 or 403.
3. Compare GET /api/v1/tables/{id} and GET /api/v1/tables/{id}/fields with the snapshot using authorized setup access. Verify required keys, types, Formula/Mirror results and freshness. Check raw list and direct-row responses for unauthorized columns, helpers and records. No per-request field projection is established.

**Acceptance** — Record separate outcomes for authenticated test retrieval and anonymous Pages access. Require valid JSON, browser access and server-side data minimization for each passing mode. If either public prerequisite fails, stop the public integration and report the gap. A separately approved labeled mock demonstration can test layout and grouping only. It cannot pass live retrieval.

### Common read contract for Phases 2–4

Each query below uses read-only POST /api/v1/tables/{id}/get-rows ([REST guide §§4–6](docs/tablda/01_REST_API.md)). Send page starting at 1 and rows_per_page (proposed 50) every time. Use applied_filters with field, f_type, positive applied_index and checked values. Default AND combines filters. Use ordered sort keys and traverse data.rows to rows_count, checking for duplicates, stalled pages and version_hash changes. Respect 60 requests/minute and Retry-After. Reject redirects, non-JSON and incomplete results. Preserve zero, null, empty text and missing keys separately. Test desktop and mobile with known sanitized expected results.

## Phase 2 — B · Group Standings

**Objective** — Validate single-table retrieval.

**Deliverable** — Group standings prototype with sanitized test evidence.

- [ ] Query Teams 2099 by `fld__3` A or B. Show `fld__0` name, `fld__1` organizer rank, `matchwdtotal_10AWI` group WD and `matchpdtotal_12Lt0` group PD. Order by confirmed rank. Mark missing ranks pending.
- [ ] MP/W/L (`matchtotal_10jlO`, `matchwontotal_9Ba6`, `matchlosttotal_10HZi`) include knockout play. Require group-only outputs before labeling them group statistics. PF, PA, Pts and exact Diff meaning need organizer confirmation.

**Acceptance** — Force multiple pages. Each complete group returns seven distinct teams, no cross-group records and the supplied ranks and differentials. Mixed-stage fixtures must expose no misleading group totals. Document unavailable columns separately from retrieval success.

## Phase 3 — D · Team Details

**Objective** — Validate related records in both team roles.

**Deliverable** — Team detail prototype with sanitized test evidence.

- [ ] GET /api/v1/tables/2099/rows/{rowId} for B identity and statistics plus `fld__2` introduction. Require data.id to match even on HTTP 200. Stop on missing or ambiguous identity.
- [ ] Query Team Matches 2103 with filter_key A on `teamhname_2m1G` and B on `teamgname_4vu5` equal to the exact team name. Set applied_filter_conditions to "A OR B". Return `matchno_1ovk`, `day_13yXB`, `timeslot_2OhE`, `stagename_47nB`, both names, `teamhresult_17Dv7`, `teamgresult_25qn9` and the side wins below.
- [ ] Only with roster clearance, query Team Members 2098 by `fld__0` team name AND `fld__4vpD` = 参加比赛(Competing). Name and gender are `fld__1` and `fld__35kS`. Primary events, jersey number, crest and points totals lack confirmed mappings.

**Acceptance** — Compare both roles against known fixtures including knockout opponents. Each fixture appears once with correct perspective. Flag duplicate team names. Exclude unrelated and training-only members. Withhold roster reads without permission.

## Phase 4 — E · Match Details

**Objective** — Validate multi-level retrieval.

**Deliverable** — Fixture, event and game detail prototype with sanitized test evidence.

- [ ] Query 2103 by integer `matchno_1ovk`. Require one parent. Reuse D fixture fields plus `startingtime_0GCt`, `court_3FCB`, `status_17wdr`, groups `fld__4o0O` and `gwDUQv_21Tw2`, and score `teamhwins_15Ysk` / `teamgwins_22ciM`.
- [ ] Query INDV Matches 2101 and Games 2112 separately by integer `teammatch_2hHJ` equal to that fixture number. Order events by `number_0`. Show category `fld__5yLc`, court `court_5gzM`, games won `hgameswon_142sK` / `ggameswon_23gB4` and results `hometeamresult_4` / `guestteamresult_10`.
- [ ] Within the fixture associate games by `number_0`. In Games, `fld__5yLc` is the game sequence. Show `status_22onb`, `pointsh_37Ywo`, `pointsg_38uwK`, `resulth_11nK8` and `resultg_129RO`.

**Acceptance** — Five events per ordinary fixture, one group game or up to three knockout games per event. Verify side order, unused third slots, score states and returned winners. Reject orphan or mismatched children. Confirm forfeits and partial results with organizers. Record evidence in [test cases](docs/TEST_CASES.md) before any expansion.

## Phase 5 — Complete public website

**Objective** — Integrate A–F.

- [ ] Implement approved overview, schedule and bracket designs.
- [ ] Connect navigation and verify responsive states.

**Deliverables** — Public site candidate.

**Acceptance criteria** — All six pages pass approved desktop and mobile scenarios.

## Phase 6 — GitHub Pages deployment

**Objective** — Publish the approved public site.

- [ ] Review visitor files and obtain remote, push and deployment approvals before acting.
- [ ] Publish approved public files and verify hosted paths.

**Deliverables** — GitHub Pages release and verification record.

**Acceptance criteria** — Hosted pages load and private files are excluded.

## Phase 7 — Authentication and authorized data updates

**Objective** — Enable approved protected workflows.

- [ ] Verify backend enforcement and implement approved G–L access.
- [ ] Obtain explicit write approval before implementing updates against test data.

**Deliverables** — Protected pages and permission tests.

**Acceptance criteria** — Allowed changes persist and denied operations leave test data unchanged.

## Phase 8 — Testing and evaluation

**Objective** — Evaluate feasibility and limitations.

- [ ] Run the test matrix and document failures.
- [ ] Retest fixes and assess API gaps.

**Deliverables** — Evaluation report.

**Acceptance criteria** — Each scenario has evidence or a documented blocker and impact.

## Phase 9 — Generalization for other TablDA applications

**Objective** — Make the approach reusable.

- [ ] Extract schema, design and API mapping templates.
- [ ] Walk through onboarding another application.

**Deliverables** — Reusable guide and prompts.

**Acceptance criteria** — A reviewer can trace the process from schema to hosting without tournament-specific assumptions.
