# Task 9: Pagination Patterns for List Endpoints

## 1. Objective

Compare pagination strategies for list endpoints and recommend a default
pattern that scales well for the orchestrator's APIs.

---

## 2. Strategy 1: Offset/Limit Pagination

**How it works:** The client passes an `offset` (number of rows to skip) and
a `limit` (max rows to return). The server runs something like
`SELECT * FROM table ORDER BY id LIMIT :limit OFFSET :offset`.

**Pros**
- Simple to implement and reason about.
- Supports random access to any page (`offset = page * limit`).
- Easy to show total count and total pages in the UI.

**Cons**
- Poor performance on large offsets — the database still has to scan and
  discard all skipped rows, so `OFFSET 1000000` gets progressively slower as
  the table grows.
- Inconsistent results during concurrent inserts/deletes — if rows are
  added or removed between page requests, items can be skipped or
  duplicated across pages (the classic "page drift" problem).
- Requires a stable, indexed `ORDER BY` to avoid undefined row ordering.

**Best fit:** Small to medium datasets, admin tools, or any list where the
data is fairly static and users expect to jump to arbitrary pages.

---

## 3. Strategy 2: Cursor-Based Pagination

**How it works:** Instead of an offset, the server returns an opaque
`cursor` (often an encoded value derived from the last row's sort key,
e.g. `id` or `created_at`). The next request passes that cursor back, and
the query becomes `WHERE id > :cursor ORDER BY id LIMIT :limit`.

**Pros**
- Stable under concurrent writes — each page is anchored to a specific row
  value, not a row count, so inserts/deletes elsewhere don't cause skips or
  duplicates.
- Scales well — the indexed `WHERE` clause is fast regardless of how deep
  into the dataset the cursor points, unlike `OFFSET`.
- Works naturally with real-time or streaming data (e.g. activity feeds,
  logs, event streams).

**Cons**
- Added complexity — cursors must be encoded/decoded, and sort keys must be
  unique and stable (often a composite of `created_at` + `id` to break ties).
- No random page access — clients can only move forward/backward from a
  known cursor, not jump to "page 7."
- Harder to display total counts or page numbers in the UI without an
  extra (separate) count query.

**Best fit:** Large or fast-growing datasets, infinite-scroll UIs, APIs
consumed by other services, or any endpoint where data changes frequently
between requests.

---

## 4. Strategy 3: Page-Number Pagination

**How it works:** A user-friendly variant of offset/limit where the client
passes a `page` number and `page_size` instead of a raw offset. The server
converts this internally: `offset = (page - 1) * page_size`.

**Pros**
- More intuitive API surface for clients and easier to expose in UI
  controls ("Page 3 of 12").
- Same simplicity benefits as offset/limit.

**Cons**
- Inherits all the downsides of offset/limit under the hood (large-offset
  performance, drift under concurrent writes) — it's a presentation layer
  on top of the same mechanism, not a fix for it.

**Best fit:** Same as offset/limit — useful when product requirements
specifically call for page numbers in the UI (e.g. paginated search results
with numbered page links).

---

## 5. Comparison Table

| Dimension | Offset/Limit | Page-Number | Cursor-Based |
|---|---|---|---|
| **Performance at scale** | Degrades with large offsets (full scan + discard) | Same as offset/limit | Consistently fast — indexed lookup regardless of depth |
| **Consistency under writes** | Can skip/duplicate rows on concurrent insert/delete | Same issue as offset/limit | Stable — anchored to a row value, not a count |
| **Implementation complexity** | Low | Low | Moderate (cursor encoding, stable sort keys) |
| **Random page access** | Yes | Yes (it's the main selling point) | No — sequential only |
| **Total count / page numbers in UI** | Easy | Easy | Harder, needs extra query |
| **Best-fit use case** | Small/medium static datasets, admin tools | UI-driven lists with numbered pages | Large datasets, feeds, logs, high write-throughput APIs |

---

## 6. Recommendation

**Default pattern: cursor-based pagination** for the orchestrator's list
endpoints.

Rationale:
- Orchestrator data (jobs, tasks, events, logs) tends to be write-heavy and
  growing continuously, which is exactly where offset/limit's consistency
  and performance problems show up.
- Cursor-based pagination keeps response times flat as datasets grow,
  which matters for long-lived production APIs.
- Random page access and total counts are rarely required for
  machine-to-machine or infinite-scroll consumption, which is the primary
  use case for these APIs.

Offset/limit (or its page-number variant) can still be used as a secondary
option for small, bounded, low-write datasets (e.g. a list of configured
integrations) where simplicity and random page access matter more than
scale.

### Standard response shape

```json
{
  "data": [
    { "id": "task_123", "name": "Example task" },
    { "id": "task_124", "name": "Another task" }
  ],
  "next_cursor": "eyJpZCI6InRhc2tfMTI0In0=",
  "has_more": true
}
```

Field definitions:

| Field | Type | Description |
|---|---|---|
| `data` | array | The page of results, in stable sort order. |
| `next_cursor` | string \| null | Opaque cursor to pass as `cursor` on the next request. `null` when there are no more results. |
| `has_more` | boolean | Convenience flag so clients don't need to infer end-of-list from `next_cursor` alone. |

Request convention:

```
GET /v1/tasks?limit=50&cursor=eyJpZCI6InRhc2tfMTI0In0=
```

- `limit` — max items per page (server enforces a sane max, e.g. 100).
- `cursor` — omitted on the first request; echoed back from the previous
  response's `next_cursor` on subsequent requests.

This shape is consistent across all orchestrator list endpoints, so
clients (and SDKs) can implement one generic pagination helper rather than
custom logic per endpoint.
