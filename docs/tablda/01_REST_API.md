# 01 — TablDA REST API (subset used by the tournament portal)

This file describes only the TablDA REST API calls the tournament portal needs:

| # | Purpose | Method and path |
|---|---|---|
| 1 | Log in (get a token) | `POST /api/login` |
| 2 | Log out | `POST /api/logout` |
| 3 | Current user | `GET /api/me` |
| 4 | List available tables | `GET /api/v1/tables` |
| 5 | Get one table | `GET /api/v1/tables/{id}` |
| 6 | List table columns | `GET /api/v1/tables/{id}/fields` |
| 7 | Get one column | `GET /api/v1/tables/{id}/fields/{fldId}` |
| 8 | Query rows | `POST /api/v1/tables/{id}/get-rows` |
| 9 | Get one row | `GET /api/v1/tables/{id}/rows/{rowId}` |
| 10 | Create a row | `POST /api/v1/tables/{id}/rows` |
| 11 | Update a row | `PUT /api/v1/tables/{id}/rows/{rowId}` |
| 12 | Delete a row | `DELETE /api/v1/tables/{id}/rows/{rowId}` |

The full TablDA API (views, row groups, DDLs, permissions, files, alerts and so on) is in
[`tablda_api.json`](tablda_api.json), an OpenAPI 3.1 file generated from the TablDA
code. Use it only as a reference for calls not listed here. That file is incomplete in
several places, and this document overrides it where they differ:

- it has **no auth endpoints** (`/api/login`, `/api/logout`, `/api/me`);
- it lists the server as `http://tablda_local.com/api/v1` (a developer machine);
- it does not show that every response is wrapped in `{"data": …}`;
- for rows it gives the request body as "array of strings" and the response as
  `string`. The real shapes are described below.

The behaviour below was checked against the TablDA source code (December 2026).
Items marked **To verify** have not been tested against the live server.

---

## 1. Basics

### Base URL

```
https://tablda.com/api          auth endpoints (login, logout, me)
https://tablda.com/api/v1       table, column and row endpoints
```

Keep the host in one config value (`js/config.js`), so a staging host can be used.

### Requests and responses

- Send and receive JSON: `Content-Type: application/json`, `Accept: application/json`.
- After login, send the token on every call: `Authorization: Bearer <token>`.
- Successful responses are HTTP 200 with the payload under `data`:
  `{"data": …}`. Exceptions: login returns `{"token": …}`, delete returns
  `{"message": "Deleted!"}`, logout returns `{"success": true}`.
- IDs (`table id`, `field id`, `row id`) are integers.

### Errors

| Status | When | Body |
|---|---|---|
| 401 | missing, invalid or expired token; wrong login | `{"message": "…"}` or `{"error": "…"}` |
| 403 | the user has no right to the table or action | `{"message": "This action is unauthorized."}` |
| 422 | request validation failed | `{"message": "…", "errors": {"<param>": ["…"]}}` |
| 429 | rate limit hit | `Retry-After` header |
| 500 | server error (see the known defects in §6) | `{"message": "…"}` |

An unknown URL does **not** return 404: TablDA answers with a 302 redirect to `/`.
Treat any non-JSON response as an error.

### Rate limit

60 requests per minute per user (or per IP before login). A page that needs several
tables should load them in parallel once and cache the result, not poll.

---

## 2. Authentication

TablDA uses JWT bearer tokens. There is no OAuth, no API key, and no anonymous access:
**every `/api/v1` call needs a token** (see §7 for what this means for public pages).

### 2.1 `POST /api/login`

Request:

```json
{ "username": "player@example.com", "password": "secret" }
```

- `username` must be the account **e-mail address**. Login by username is disabled in
  TablDA: a non-e-mail value always fails with 401.
- Both fields are required (422 if missing).

Success (200):

```json
{ "token": "eyJ0eXAiOiJKV1QiLCJhbGciOi..." }
```

Failures (401): `{"error": "Invalid credentials."}`,
`{"error": "Your account is banned by administrators."}`,
`{"error": "Please confirm your email address first."}`.

Token lifetime: **60 minutes** (server default `JWT_TTL`). There is **no refresh
endpoint** in the REST API. When a call returns 401, send the user back to the login
page. Store the token in `sessionStorage`, not in a cookie and not in the source.

### 2.2 `POST /api/logout`

Header `Authorization: Bearer <token>`. Invalidates the token.
Response: `{"success": true}`.

### 2.3 `GET /api/me`

Returns the signed-in user:

```json
{ "data": { "id": 12, "first_name": "Ann", "last_name": "Lee", "username": "ann",
            "email": "ann@example.com", "avatar": "…", "role_id": 2, "status": "Active", … } }
```

Use it to show who is logged in and to check that a stored token is still valid.

---

## 3. Tables

### 3.1 `GET /api/v1/tables`

Lists the tables the user owns plus tables shared with them (with the "reference"
right). The tournament tables belong to the TablDA user `tutorials@tablda.com`; they
appear here for another user only if they are shared with that user.

```json
{ "data": [
  { "id": 345, "name": "Teams", "db_name": "teams_7a1c", "user_id": 77,
    "max_rows_in_link_popup": 20,
    "_fields": [ { "id": 9001, "table_id": 345, "field": "team_name", "name": "Team Name",
                   "input_type": "Input", "f_type": "String", "is_showed": 1, "order": 1, … } ],
    "_user": { … }, "_table_permissions": [ … ], … },
  …
] }
```

The portal should not depend on this call: table IDs are fixed and listed in
`02_DATA_SCHEMA.md`. Use it only for setup and debugging.

### 3.2 `GET /api/v1/tables/{id}`

Returns one table's settings: `{"data": {Table}}`. The object has about 200
properties (see schema `Table` in `tablda_api.json`). Useful ones:

| Property | Meaning |
|---|---|
| `id`, `name` | table ID and display name |
| `user_id` | owner's user ID |
| `num_rows`, `num_columns` | counts |
| `version_hash` | changes whenever data in the table changes |
| `rows_per_page` | default page size in the TablDA UI |

403 if the user cannot open the table.

---

## 4. Columns (fields)

In TablDA a column is called a **field**. Each field has:

- `field`: the **database key** of the column (for example `team_name`). Row data uses
  this key, and so do filters, sorting and writes.
- `name`: the display name shown in TablDA (for example `Team Name`).

Always use `field` in API calls and `name` (or your own label) in the UI.

### 4.1 `GET /api/v1/tables/{id}/fields`

Returns the table's columns that the user may see, with that user's header settings:
`{"data": [TableField, …]}`. Useful properties:

| Property | Meaning |
|---|---|
| `id` | field ID |
| `field` | column key used in rows |
| `name` | display name |
| `f_type` | data type: `String`, `Text`, `Long Text`, `Integer`, `Decimal`, `Currency`, `Percentage`, `Date`, `Date Time`, `Time`, `Duration`, `Boolean`, `Email`, `Color`, `Rating`, `Progress Bar`, `User`, `Attachment`, `Auto Number`, `Auto String`, `RefTable`, `RefField`, `TableId`, … |
| `input_type` | how the value is set: `Input`, `Formula`, `Mirror`, `S-Select`, `S-Search`, `S-SS` (single choice), `M-Select`, `M-Search`, `M-SS` (multiple choice) |
| `formula` | formula text if `input_type` is `Formula` |
| `f_required` | 1 if a value is required |
| `f_default` | default value |
| `ddl_id` | drop-down list attached to the field, if any |
| `unit` | unit label |
| `order`, `is_showed` | column order and visibility in the TablDA grid |

Formula and Mirror fields are **calculated by TablDA**: read them, never write them.

### 4.2 `GET /api/v1/tables/{id}/fields/{fldId}`

Returns one field: `{"data": TableField}`.

---

## 5. Rows

### Row object

A row is a flat JSON object keyed by field `field` keys, plus system columns:

```json
{
  "id": 15,
  "row_order": 15,
  "team_name": "Team A1",
  "group": "A",
  "wins": 3,
  "losses": 1,
  "created_by": 77, "created_on": "2026-11-02 10:15:00",
  "modified_by": 77, "modified_on": "2026-11-20 18:02:11",
  "row_hash": "…"
}
```

Rows from TablDA may also carry helper properties whose names start with `_`
(attached files, row groups, conditional formats, favourites…). Ignore them.
Formula fields return the computed value under the field key; the formula text is in
`<field>_formula`.

### 5.1 `POST /api/v1/tables/{id}/get-rows` — query rows

This is a `POST` because the query goes in the body. It only reads.

Request body (all keys optional unless marked):

| Key | Type | Meaning |
|---|---|---|
| `page` | int, **always send** | page number, from 1 |
| `rows_per_page` | int, **always send** | page size. `0` or missing → 10. No upper limit is enforced; keep it ≤ 500 |
| `sort` | array | `[{"field": "wins", "direction": "desc"}, …]`, applied in order, then by `row_order` |
| `search_words` | string or array | text search. String form: `"red AND blue"`, `"red OR blue"` (`&` = AND, `,` or `\|` = OR). Array form: `[{"word": "red", "type": "and"}]` |
| `search_columns` | array | field keys to search in; search is ignored without it |
| `applied_filters` | array | exact-value filters, see below |
| `applied_filter_conditions` | string | logic between filters, see below |
| `row_id` | int or array | return only these row IDs |

**Search** matches with `LIKE %word%`. Put the word in double quotes (`"\"A1\""`) for
an exact match. A word containing commas is split into an `IN (…)` list.

**Filters** select rows whose field value equals one of the listed values:

```json
"applied_filters": [
  { "field": "group", "f_type": "String", "applied_index": 1, "filter_key": "A",
    "values": [ { "val": "A", "checked": 1 } ] },
  { "field": "stage", "f_type": "String", "applied_index": 2, "filter_key": "B",
    "values": [ { "val": "Group", "checked": 1 }, { "val": "Final", "checked": 1 } ] }
]
```

- `applied_index` must be **> 0**, or the filter is ignored.
- Only values with `checked: 1` are used. Several values in one filter are OR-ed.
- `val: ""` matches empty / NULL.
- For multiple-choice fields (`M-Select` etc.) the match is `LIKE %val%`.
- A range filter is also possible:
  `{"field": "wins", "f_type": "Integer", "applied_index": 1, "filter_type": "range",
  "values": {"min": {"selected": 2}, "max": {"selected": 5}}}`.

By default all filters are AND-ed. For other logic, give each filter a `filter_key`
letter and send `applied_filter_conditions`, for example to get matches where a team
is home **or** guest:

```json
{
  "page": 1, "rows_per_page": 200,
  "applied_filters": [
    { "field": "home_team", "f_type": "String", "applied_index": 1, "filter_key": "A",
      "values": [ { "val": "Team A1", "checked": 1 } ] },
    { "field": "guest_team", "f_type": "String", "applied_index": 2, "filter_key": "B",
      "values": [ { "val": "Team A1", "checked": 1 } ] }
  ],
  "applied_filter_conditions": "A OR B"
}
```

Syntax: letters, `AND`, `OR`, parentheses; AND binds tighter than OR; at most 100
characters. An invalid expression is ignored (filters fall back to AND).

Response:

```json
{ "data": {
  "rows": [ {Row}, … ],
  "rows_count": 42,
  "global_rows_count": 120,
  "version_hash": "c1f0…",
  "filters": [], "row_group_statuses": [], "row_group_toggles": []
} }
```

- `rows_count`: rows matching the query (all pages). Use it for paging.
- `global_rows_count`: all rows of the table.
- `version_hash`: changes when the table data changes; compare it to decide whether
  cached data is stale.
- Ignore `filters`, `row_group_statuses` and `row_group_toggles` (used by the TablDA UI).

For a user who is not the table owner, TablDA returns only the rows that user's
sharing rights allow.

### 5.2 `GET /api/v1/tables/{id}/rows/{rowId}` — one row

Response: `{"data": {Row}}`. If the row does not exist the response is still 200,
with `data` empty (`[]` or `{}`), so check for `data.id`.

### 5.3 `POST /api/v1/tables/{id}/rows` — create a row

```json
{ "fields": { "team_match_id": 7, "category": "Men's Doubles 1", "score_home": 15, "score_guest": 12 } }
```

- `fields` (required) is an **object** keyed by field `field` keys.
- Unknown keys are dropped silently. Do not send `id`; omit Formula and Mirror fields.
- TablDA then runs its formulas, alerts and table versioning as if the row was added
  in the UI.

Response: `{"data": {Row}}`, the new row as stored, with its `id` and computed fields.
Errors: 422 if `fields` is missing, 403 without the add right.

### 5.4 `PUT /api/v1/tables/{id}/rows/{rowId}` — update a row

```json
{ "fields": { "score_home": 15, "score_guest": 13 } }
```

Only the keys sent are changed. Response: `{"data": {Row}}`, the updated row with
recalculated formulas. Errors: 422, 403.

### 5.5 `DELETE /api/v1/tables/{id}/rows/{rowId}` — delete a row

Send an empty `fields` object in the JSON body (see §6):

```json
{ "fields": {} }
```

Response: `{"message": "Deleted!"}`. Error: 403 without the delete right.

---

## 6. Known defects to work around

| Defect | Workaround |
|---|---|
| `get-rows` without `page` or `rows_per_page` fails with 500 | always send both |
| `DELETE …/rows/{rowId}` without a `fields` array fails with 500 | send `{"fields": {}}` |
| `GET …/rows/{rowId}` for a missing row returns 200 with empty data | check `data.id` |
| Unknown URL returns 302 to `/`, not 404 | treat non-JSON responses as errors |
| Unknown keys in `fields` are dropped without an error | read back the returned row if a write matters |
| No token refresh endpoint | re-login on 401 |

---

## 7. Open questions for a browser-only site (GitHub Pages)

These decide whether the portal can call TablDA directly from the browser. Resolve
them before building pages that depend on them.

| Question | State | Notes |
|---|---|---|
| Is the REST API enabled on tablda.com? | **To verify** | the API exists only when the server has `EXPOSE_API=true` |
| CORS for `/api/*` | **Missing** | TablDA sends no CORS headers on the REST API, including on `OPTIONS` pre-flight responses. A browser on another domain cannot call it (the `Authorization` header and JSON body always trigger a pre-flight). TablDA must add CORS for the portal's origin before any page can load data. |
| Public read-only access (Pages A–F) | **Missing** | every `/api/v1` call needs a JWT; there is no anonymous or read-only key. Do **not** put a TablDA login or token in the site source. Options: a TablDA change for public read access to shared tables, or a small proxy that holds a read-only account's credentials. |
| User login (Pages G–L) | **Available** | `POST /api/login` + bearer token; TablDA enforces each user's table rights. Tables of `tutorials@tablda.com` must be shared with those users. |
| Token lifetime | 60 min, no refresh | long scoring sessions will hit re-login |

---

## 8. Example client (`js/api.js`)

```js
// js/config.js defines: window.TABLDA = { host: "https://tablda.com" };
const API = `${window.TABLDA.host}/api`;

function token() { return sessionStorage.getItem("tablda_token"); }

async function call(method, path, body) {
  const headers = { "Accept": "application/json" };
  if (body !== undefined) headers["Content-Type"] = "application/json";
  if (token()) headers["Authorization"] = `Bearer ${token()}`;

  const res = await fetch(`${API}${path}`, {
    method, headers, body: body === undefined ? undefined : JSON.stringify(body),
  });
  const isJson = (res.headers.get("Content-Type") || "").includes("application/json");
  const payload = isJson ? await res.json() : null;

  if (res.status === 401) { sessionStorage.removeItem("tablda_token"); }
  if (!res.ok || !isJson) {
    const msg = payload?.message || payload?.error || `HTTP ${res.status}`;
    throw Object.assign(new Error(msg), { status: res.status, payload });
  }
  return payload;
}

export async function login(email, password) {
  const { token } = await call("POST", "/login", { username: email, password });
  sessionStorage.setItem("tablda_token", token);
}
export const logout   = () => call("POST", "/logout").finally(() => sessionStorage.removeItem("tablda_token"));
export const me       = () => call("GET", "/me").then(r => r.data);
export const getTable = (id) => call("GET", `/v1/tables/${id}`).then(r => r.data);
export const getFields = (id) => call("GET", `/v1/tables/${id}/fields`).then(r => r.data);

export function getRows(tableId, query = {}) {
  return call("POST", `/v1/tables/${tableId}/get-rows`, { page: 1, rows_per_page: 200, ...query })
    .then(r => r.data); // { rows, rows_count, version_hash, … }
}
export async function getAllRows(tableId, query = {}) {
  const per = 500, out = [];
  for (let page = 1; ; page++) {
    const { rows, rows_count } = await getRows(tableId, { ...query, page, rows_per_page: per });
    out.push(...rows);
    if (out.length >= rows_count || rows.length === 0) return out;
  }
}
export const getRow    = (t, id)         => call("GET", `/v1/tables/${t}/rows/${id}`).then(r => (r.data && r.data.id ? r.data : null));
export const createRow = (t, fields)     => call("POST", `/v1/tables/${t}/rows`, { fields }).then(r => r.data);
export const updateRow = (t, id, fields) => call("PUT", `/v1/tables/${t}/rows/${id}`, { fields }).then(r => r.data);
export const deleteRow = (t, id)         => call("DELETE", `/v1/tables/${t}/rows/${id}`, { fields: {} });

// Filter helper: eq(field, ...values) → one applied filter
export function eq(field, values, { key, index = 1, type = "String" } = {}) {
  return { field, f_type: type, applied_index: index, filter_key: key,
           values: [].concat(values).map(v => ({ val: v, checked: 1 })) };
}
```

Usage, Page E (match details):

```js
const match = await getRow(TABLES.teamMatches, matchId);
const indv  = await getAllRows(TABLES.indvMatches, {
  applied_filters: [eq("team_match", match.id)],
  sort: [{ field: "order", direction: "asc" }],
});
```

Table IDs and field keys (`TABLES.teamMatches`, `team_match`, …) come from
`02_DATA_SCHEMA.md`; the ones above are placeholders.
