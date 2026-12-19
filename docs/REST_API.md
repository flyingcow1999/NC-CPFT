# TablDA REST API review

[December REST guide](tablda/01_REST_API.md) §§1–7 reports source-code behavior. No deployment was tested. Its introduction explicitly overrides [generated OpenAPI](tablda/tablda_api.json) for authentication, host, envelopes and row shapes. The latter's developer server and string schemas are unsuitable for integration. §8 is illustrative client code only.

## Transport and discovery

§§1–4 document HTTPS on tablda.com with /api for authentication and /api/v1 for tables. Obtain an approved test host first. Use native fetch with JSON Accept and Content-Type, and bearer authentication per [access notes](AUTHENTICATION.md). Success normally returns HTTP 200 with a data property. IDs are integers.

Under /api/v1, GET /tables lists owned and reference-shared tables for discovery. GET /tables/{id} gives settings and version_hash. Append /fields for visible columns or /fields/{fldId} for one. Compare field, name, f_type, input_type, f_required and ddl_id against [snapshot mappings](DATA_SCHEMA.md). Use field as the JSON key. UI visibility cannot enforce security.

## Reads

§§5.1–5.2 and §6 use paths relative to /api/v1/tables/{id}.

- POST /get-rows is read-only. Example B request for Teams 2099 follows.

```json
{"page":1,"rows_per_page":50,"applied_filters":[{"field":"fld__3","f_type":"String","applied_index":1,"values":[{"val":"A","checked":1}]}]}
```

- Always send both paging keys. §5.1 mentions a missing-size default of ten but §6 warns of HTTP 500. Start at 1 with a positive size up to the recommended 500. Read data.rows until data.rows_count matches are covered. global_rows_count is table-wide. Check version_hash for changes across pages.
- Use positive applied_index and checked values. Values within one filter use OR, filters default to AND. Empty filter text matches both blank and null. Multi-choice matches substrings. For D assign filter_key A and B and applied_filter_conditions "A OR B". Invalid expressions revert to AND. Limit expressions to 100 characters.
- search_words needs search_columns. sort takes ordered field/direction objects followed by row_order. row_id selects one or several row IDs. Use separate queries per [relationship](RELATIONSHIPS.md). No nested expansion established.
- GET /rows/{rowId} returns data with a flat row. Missing rows can return 200 with an empty object or array. Check data.id. Read computed values directly and ignore helper properties and formula text.

## Changes and failures

§§5.3–6 document POST /rows and partial PUT /rows/{rowId} using a fields object. Omit id, Formula and Mirror. Unknown keys can disappear silently. Verify returned data and refreshed dependent results after any future approved test. DELETE /rows/{rowId} documents an empty fields object and a message response despite §6 using the word array. Confirm before considering deletion. No writes authorized.

§§1, 6–7 report 401 requiring sign-in, 403 denial, 422 validation errors, 429 with Retry-After and 500 server errors. Reject redirects to the home page and non-JSON responses. Budget 60 requests/minute per user or pre-login IP. Avoid polling. See [browser blockers](API_GAP_ANALYSIS.md).

## Phase 1 evidence and required reads
| Page | Required behavior to verify | Requested example evidence |
|---|---|---|
| B | Select Teams by group, return every page in authoritative rank order | Sanitized list with record identities, ranking, calculated statistics, zero, null, blank and pagination metadata |
| D | Select one Teams record and all Team Matches for Home OR Guest | Single record and both reference shapes, filtering syntax, stable IDs and overlapping page handling |
| E | Select one Team Matches record and scope INDV Matches and Games to parents | Nested or separate responses for group and knockout fixtures, game ordering and unused games |

Request the versioned specification, metadata export, safe field selection and error examples, access and CORS policy and approved test origin. Verify server-side exclusion of restricted fields before public reads. Confirm result freshness after recalculation. No calls made.

## Integration worksheet

Keep unsupported API details marked **TBD — awaiting official TablDA documentation**. Record deployment checks separately from contract evidence.

| Topic | Reference or evidence needed |
|---|---|
| Base URL and API version | Transport and discovery above. Approved test URL TBD |
| Authentication | [Session and access notes](AUTHENTICATION.md) |
| Table metadata and calculated fields | [Field mapping](DATA_SCHEMA.md) and guide §§3–5 |
| Record and single-record retrieval | Reads above, including empty 200 responses |
| Filtering, AND/OR, sorting and pagination | Guide §5.1 and [B/D/E tests](TEST_CASES.md) |
| Related records | [Join keys](RELATIONSHIPS.md) |
| Creation and updates | Guide §§5.3–5.4. Approval required |
| Errors and rate limits | Guide §§1, 6. Runtime results TBD |
| CORS | Guide §7. Confirm actual test origin policy |
| Example requests and responses | Guide §5.1 and [schema §§9–10](tablda/02_DATA_SCHEMA.md). Obtain sanitized deployed examples |

Illustrative empty query response fragment based on §5.1, untested and omitting other metadata.

```json
{"data":{"rows":[],"rows_count":0}}
```
