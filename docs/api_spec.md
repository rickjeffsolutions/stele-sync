# SteleSync Pro — REST API Reference
### Municipal Dashboard Integration Endpoints
#### v2.4.1 (NOT v2.4.0 — DO NOT link to old docs, Renata)

Last updated: 2026-05-09 by @t.vaszquez
Status: DRAFT / mostly accurate / good enough to ship

---

> NOTE: interment_id and stele_id are NOT the same thing. I have explained this
> four times in standups. Please read this section before opening another ticket.

---

## Base URL

```
https://api.stelesync.io/v2
```

Staging is on port 8443 for reasons I will never forgive:

```
https://staging.stelesync.io:8443/v2
```

---

## Authentication

All requests require a bearer token. Get one from the `/auth/token` endpoint.
Token lifetime is 3600s unless the municipal config overrides it (see JIRA-8827).

```
Authorization: Bearer <your_token>
```

We also support API key auth for legacy clients (looking at you, Łódź integration):

```
X-SteleSync-Key: <api_key>
```

Internal note: the API key flow has a bug where it ignores rate limits on `GET /records/*`.
Ticket #441. Filed March 14. Still open. Merci de ne pas en parler aux clients.

---

## Endpoints

### Records

#### GET /records

Returns a paginated list of interment records for the requesting municipality.

**Query Parameters**

| Param | Type | Required | Notes |
|---|---|---|---|
| page | int | no | default 1 |
| per_page | int | no | default 50, max 200 |
| cemetery_id | uuid | no | filter by site |
| surname | string | no | partial match, case-insensitive |
| date_from | ISO8601 | no | interment date range start |
| date_to | ISO8601 | no | interment date range end |
| include_unnamed | bool | no | default false — see below |

`include_unnamed` defaults to false because about 12% of legacy records have no
name fields at all. Historical import. Don't ask. CR-2291.

**Response 200**

```json
{
  "data": [
    {
      "id": "rec_7f3a9c",
      "interment_id": "INT-0042918",
      "stele_id": "STL-009183",
      "surname": "Vanhouteghem",
      "given_names": ["Pieter", "Anselmus"],
      "date_of_birth": "1887-03-22",
      "date_of_death": "1951-11-04",
      "date_of_interment": "1951-11-08",
      "cemetery_id": "cem_brno_central",
      "plot_ref": "B-14-22",
      "status": "verified",
      "stele_condition": "worn",
      "last_photographed": "2024-09-15T00:00:00Z",
      "metadata": {}
    }
  ],
  "total": 4821,
  "page": 1,
  "per_page": 50
}
```

---

#### GET /records/:id

Fetch single record. `id` here is the `rec_` prefixed ID, NOT the interment_id.
I know it's confusing. The legacy schema predates me by 11 years.

**Response 200** — same shape as a single element in the array above.

**Response 404**

```json
{ "error": "record_not_found", "id": "<requested_id>" }
```

---

#### POST /records

Create a new interment record. Only users with `records:write` scope can do this.

```json
{
  "interment_id": "INT-0051002",
  "stele_id": "STL-010044",
  "surname": "Djordjevic",
  "given_names": ["Milena"],
  "date_of_birth": "1932-07-19",
  "date_of_death": "2011-02-28",
  "date_of_interment": "2011-03-04",
  "cemetery_id": "cem_brno_central",
  "plot_ref": "C-07-05"
}
```

`stele_id` is optional on create. You can attach it later via `PATCH /records/:id`.
If you send both a `stele_id` and a `plot_ref` that already maps to a different stele,
the API will return a 409. TODO: ask Dmitri if we should auto-resolve this or just
hard-reject. For now it hard-rejects.

**Response 201** — full record object.

---

#### PATCH /records/:id

Partial update. Only send fields you want to change. The usual.

Fields you CANNOT patch:
- `interment_id` (immutable after first sync — file a data correction request)
- `cemetery_id` (use the transfer endpoint, see below)
- `created_at` (obviously)

**Response 200** — updated record.

---

#### DELETE /records/:id

Soft-delete only. The record is marked `status: archived` and removed from default
query results. Hard delete requires a separate municipal data officer request process.
We are not building that into the API. Non, vraiment pas.

---

### Steles

#### GET /steles/:stele_id

Returns stele metadata, condition history, and photo references.

```json
{
  "stele_id": "STL-009183",
  "material": "granite",
  "inscription_language": "nl",
  "condition_current": "worn",
  "condition_history": [
    { "date": "2019-06-01", "condition": "fair", "assessed_by": "r.nowak@brno.cz" },
    { "date": "2024-09-15", "condition": "worn", "assessed_by": "fieldbot_v3" }
  ],
  "photos": [
    {
      "photo_id": "ph_88a12c",
      "captured": "2024-09-15T14:22:00Z",
      "url": "https://cdn.stelesync.io/photos/ph_88a12c.jpg",
      "source": "drone_survey"
    }
  ],
  "linked_record": "rec_7f3a9c"
}
```

---

#### POST /steles/:stele_id/photos

Upload a new photo for a stele. Multipart form, field name `image`.
Max 12MB. JPEG or PNG only. We tried HEIC. We will never try HEIC again.

Response includes the new `photo_id` and a CDN URL.

---

### Transfers

#### POST /records/:id/transfer

Move a record from one cemetery to another. Creates an audit trail entry.
Requires `records:transfer` scope, which most API clients don't have.
Contact municipal ops.

```json
{
  "target_cemetery_id": "cem_brno_south",
  "reason": "administrative_correction",
  "notes": "Plot numbering error on original interment filing"
}
```

---

### Bulk Operations

#### POST /bulk/import

CSV or JSON import. Max 5000 records per request. Field mapping is documented
separately in `docs/bulk_import_field_map.md` which I have not written yet.
TODO: write that doc before the Krakow demo (this week — не успею наверное).

Returns a `job_id`. Poll `/bulk/jobs/:job_id` for status.

#### GET /bulk/jobs/:job_id

```json
{
  "job_id": "job_99fb21",
  "status": "processing",
  "submitted_at": "2026-05-09T01:44:22Z",
  "records_total": 1200,
  "records_processed": 847,
  "records_failed": 3,
  "errors": [
    { "row": 412, "field": "date_of_interment", "error": "invalid_date_format" }
  ]
}
```

847 — that's not a magic number, that's just where the last test import got to
before I killed it. Real batches go to completion.

---

## Error Codes

| Code | HTTP | Meaning |
|---|---|---|
| `record_not_found` | 404 | self-explanatory |
| `stele_conflict` | 409 | stele already linked to different plot |
| `scope_insufficient` | 403 | you don't have the right scope |
| `rate_limited` | 429 | 100 req/min per token, 1000 req/min per key (lol) |
| `cemetery_not_found` | 404 | |
| `invalid_date_format` | 422 | use ISO8601 please |
| `import_too_large` | 413 | over 5000 records |
| `internal_error` | 500 | my fault, probably |

---

## Rate Limits

100 requests/minute per bearer token. 
API key clients get 1000/minute because of the Łódź contract. Don't tell anyone.

Retry-After header is set on 429 responses.

---

## Webhooks

Documented in `docs/webhooks.md`. Webhooks exist. They mostly work. 
The `stele.condition_changed` event fires twice sometimes (blocked since March 14, 
same week as #441, coincidence?). 

---

## SDK Notes

Python SDK is at `stele-sync/sdk-py`, pinned to this API version.
The JS SDK is... not pinned. Yoav said he'd handle versioning. He did not.

---

## Changelog

- **v2.4.1** — added `include_unnamed` param, fixed pagination off-by-one (it was wrong for 8 months)
- **v2.4.0** — bulk import endpoint, transfer endpoint
- **v2.3.x** — don't use. the stele_id/interment_id confusion was at its worst here
- **v2.2.0** — стабильная версия, we ran this in prod for 14 months