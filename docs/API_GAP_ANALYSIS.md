# API feasibility and open decisions

2026-12-17 desktop review. All runtime checks remain unrun. [REST guide](tablda/01_REST_API.md) §7 reports missing CORS including OPTIONS and mandatory JWT on every v1 call. Both block anonymous cross-origin live reads for A–F. CORS also blocks G–L. Static content can still be hosted. A proxy and backend changes mentioned in the guide remain outside approved scope.

## Questions for TablDA before connectivity

1. Confirm EXPOSE_API, deployed version, approved nonproduction host and test fixtures. Can that host support the development and GitHub Pages origins, OPTIONS, JSON, Authorization and required methods?
2. Is there an existing anonymous, server-projected read path excluding restricted columns, helpers and private records? The guide describes none. Never embed a shared account. If unavailable, return for an architecture or scope decision.
3. Resolve differing owner accounts in REST §§3.1, 7 and [schema](tablda/02_DATA_SCHEMA.md) introduction. Confirm sharing, table IDs, visible field metadata, reference conditions, uniqueness and sanitized responses for each role. Prove both list and direct row restrictions. Generated [OpenAPI](tablda/tablda_api.json) paths under /tables/{id}/permissions describe row and column groups but establish no effective tournament grants.
4. Confirm paging defaults, delete body discrepancy, error formats and limits in [REST notes](REST_API.md). Provide recalculation timing, session expiry settings, identity-to-assignment mapping, concurrency safeguards, audit and correction controls. Can the backend enforce simultaneous lineup release and locking?

## Page coverage

Schema §§3–6 and §9 give read recipes and candidate inputs. All depend on the gates above. G, K and L are project proposals without dedicated recipes.

| Page | Documented building blocks | Unresolved requirement |
|---|---|---|
| A | Teams and Team Matches, status_17wdr for active play | Authoritative progress and exhibition exclusions |
| B | Teams group filter and entered rank | Group-only totals and official tie decisions |
| C | Team Matches ordered by day_13yXB, timeslot_2OhE, matchno_1ovk | Time zone and stored stage labels |
| D | Team, competing members and both mirrored name filters | Consent and ambiguous names |
| E | Fixture and two child queries | Forfeit and unused game states |
| F | stage_2PW1 = Knockout, stage and match number | Correct duplicate codes and verify crossover |
| G | Current user and shared tables | Bind leader to team |
| H | Competing members and five individual lineup pairs | Side-specific grants, secrecy and lock |
| I | Games pointsh_37Ywo, pointsg_38uwK and status_22onb | Assigned scorer, finalization and conflicts |
| J | Volunteer name on individual matches | Secure assignment and permitted actions |
| K | Metadata and filtered rows | Organizer scope and dashboard metrics |
| L | Recalculated rows and generic updates | Approval, overrides and history |

Organizers and data owners should reconcile [rule conflicts](BUSINESS_RULES.md#snapshot-conflicts) before treating examples as expected outputs. Then seek approval for read-only B testing followed by D and E. Keep protected writes separately gated.

## Verification register

All runtime capabilities start as Not Verified. References below use the REST guide linked above. Update each row with dated test evidence after approval.

| Required capability | Existing API support | Supporting documentation | Test result | Identified gap | Recommended action | Status |
|---|---|---|---|---|---|---|
| Authentication | JWT | §2 | Not Verified | Effective user rights | Check approved test identity | Not Verified |
| CORS | Reported absent | §7 | Not Verified | Browser access | Confirm origins and preflight | Not Verified |
| Public reads | Reported absent | §7 | Not Verified | Anonymous safe access | Ask for existing mechanism | Not Verified |
| Metadata and field access | Visible fields | §4 | Not Verified | Restricted payloads | Compare grants and responses | Not Verified |
| List and single reads | Documented | §5 | Not Verified | Record scope | Check permitted and denied IDs | Not Verified |
| Filters, AND/OR and pagination | Documented | §5.1 | Not Verified | Completeness | Force small pages and both roles | Not Verified |
| Related and multi-level reads | Separate queries | Schema §9 | Not Verified | Key ambiguity | Compare D/E fixtures | Not Verified |
| Calculated results | Returned values | §5 | Not Verified | Freshness and stage scope | Compare authoritative records | Not Verified |
| Errors and throttling | Documented | §§1, 6 | Not Verified | Deployment behavior | Use sanitized error fixtures | Not Verified |
| Creation and updates | Documented | §§5.3–5.4 | Not Verified | Authorization and concurrency | Defer until write approval | Not Verified |
