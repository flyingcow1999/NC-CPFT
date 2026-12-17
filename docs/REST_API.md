# TablDA REST API review

For each section record the official source, applicable version and test evidence. Use sanitized JSON examples only.

## API base URL

TBD — awaiting official TablDA documentation.

Identify test and production environments separately.

## API version

TBD — awaiting official TablDA documentation.

Check version selection and compatibility.

## Authentication

TBD — awaiting official TablDA documentation.

Confirm supported access methods for browser clients.

## Table metadata retrieval

TBD — awaiting official TablDA documentation.

Check table and field discovery.

## Record retrieval

TBD — awaiting official TablDA documentation.

Document list requests and response structure.

## Single-record retrieval

TBD — awaiting official TablDA documentation.

Confirm how to select one record.

## Filtering

TBD — awaiting official TablDA documentation.

List operators and value encoding.

## AND/OR conditions

TBD — awaiting official TablDA documentation.

Verify grouping and precedence.

## Sorting

TBD — awaiting official TablDA documentation.

Confirm ordering and tie behavior.

## Pagination

TBD — awaiting official TablDA documentation.

Check limits and how to detect the last page.

## Related record retrieval

TBD — awaiting official TablDA documentation.

Identify how to traverse each relationship.

## Calculated fields

TBD — awaiting official TablDA documentation.

Check result representation and freshness.

## Record creation and updates

TBD — awaiting official TablDA documentation.

Confirm writable fields, validation and permissions.

## Error handling

TBD — awaiting official TablDA documentation.

Record status codes and error payloads.

## CORS

TBD — awaiting official TablDA documentation.

Verify allowed origins, methods and headers.

## Rate limits

TBD — awaiting official TablDA documentation.

Document quotas and retry guidance.

## Example requests and responses

TBD — awaiting official TablDA documentation.

Pair each sanitized request with its expected response.

## Phase 1 evidence and required reads

The supplied [2026北卡华人匹克球友谊赛-Table Schema.xlsx](reference/2026%E5%8C%97%E5%8D%A1%E5%8D%8E%E4%BA%BA%E5%8C%B9%E5%85%8B%E7%90%83%E5%8F%8B%E8%B0%8A%E8%B5%9B-Table%20Schema.xlsx), rules PDF and seven sketches contain no REST contract. All methods, endpoint paths, parameter names, headers, response envelopes, record structures and examples remain TBD. JSON and fetch() are project choices. Workbook labels are display names. See [relationship evidence](RELATIONSHIPS.md) and [capability review](API_GAP_ANALYSIS.md).

| Page | Required behavior to verify | Requested example evidence |
|---|---|---|
| B | Select Teams by group, return every page in authoritative rank order | Sanitized list with record identities, ranking, calculated statistics, zero, null, blank and pagination metadata |
| D | Select one Teams record and all Team Matches for Home OR Guest | Single record and both reference shapes, filtering syntax, stable IDs and overlapping page handling |
| E | Select one Team Matches record and scope INDV Matches and Games to parents | Nested or separate responses for group and knockout fixtures, game ordering and unused games |

Request the versioned specification, metadata export, safe field selection and error examples, access and CORS policy and approved test origin. Verify server-side exclusion of restricted fields before public reads. Confirm result freshness after recalculation. No calls made.
