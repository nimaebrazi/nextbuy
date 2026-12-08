# Ads API

Public ad commands exposed through the gateway. Paths are relative to the gateway base URL.

See also the gateway [API overview](../../gateway/docs/api.md).

Domain status rules, transitions, and typical flows are documented next to the code:

→ [Ad lifecycle](../src/main/java/com/nextbuy/adhub/ad/LIFECYCLE.md)

Publish always goes through moderation (`DRAFT` → `PENDING_MODERATION` → `ACTIVE`). A live ad returns to review only through a sensitive edit in the domain — that operation is not yet a public gateway endpoint.

**Auth:** all routes below require a bearer access token. The gateway sets `X-User-Id` for ownership.

---

## `POST /adhub/api/v1/ads`

Creates a **draft** ad. Persists to Postgres only — no integration / outbox event on create.

**Request body**

| Field | Type | Rules |
|-------|------|--------|
| `title` | string | Required, max 200 |
| `description` | string | Required |
| `priceAmount` | number | Required, ≥ `0.01` |
| `priceCurrency` | string | Required, 3-letter code |
| `categoryId` | UUID | Required |
| `countryId` | UUID | Required |
| `provinceId` | UUID | Required |
| `cityId` | UUID | Required |
| `neighbourhoodId` | UUID | Optional |
| `latitude` | number | Optional; must be paired with `longitude` |
| `longitude` | number | Optional; must be paired with `latitude` |

```json
{
  "title": "Example listing",
  "description": "Description text",
  "priceAmount": 1000000,
  "priceCurrency": "IRR",
  "categoryId": "00000000-0000-0000-0000-000000000001",
  "countryId": "00000000-0000-0000-0000-000000000002",
  "provinceId": "00000000-0000-0000-0000-000000000003",
  "cityId": "00000000-0000-0000-0000-000000000004",
  "neighbourhoodId": null,
  "latitude": 35.74,
  "longitude": 51.37
}
```

**Success `data`**

```json
{
  "id": "00000000-0000-0000-0000-000000000010",
  "status": "DRAFT",
  "createdAt": "2026-11-18T12:00:00Z"
}
```

---

## `POST /adhub/api/v1/ads/{adId}/submit`

Submits the owner’s ad for moderation (`PENDING_MODERATION`). Allowed from statuses that `canSubmitForModeration` permits (see lifecycle doc).

**Path:** `adId` — UUID of the ad

**Body:** none

**Success `data`**

```json
{
  "id": "00000000-0000-0000-0000-000000000010",
  "status": "PENDING_MODERATION",
  "submittedAt": "2026-11-18T12:05:00Z"
}
```

---

## `POST /adhub/api/v1/ads/{adId}/approve`

Approves a pending ad (`ACTIVE`). Requires admin authority: `ROLE_ADMIN` and `AD_APPROVE`.

Activation publishes the event that search indexing consumes (Kafka topic `adhub.ad.activated`).

**Path:** `adId` — UUID of the ad

**Body:** none

**Success `data`**

```json
{
  "id": "00000000-0000-0000-0000-000000000010",
  "status": "ACTIVE",
  "updatedAt": "2026-11-18T12:10:00Z"
}
```

---

## Not on the public gateway yet

These exist in the domain and/or as internal controllers, but are **not** routed on the gateway today. They are omitted from this public API page on purpose:

- Reject, suspend, expire, delete, and sensitive-edit commands
- Place / map endpoints under `/api/v1/places` on adhub

When they are exposed, add gateway routes and document them here; keep the lifecycle note as the status-machine source of truth.

---

## Errors

Errors use the same envelope as successes (`success: false`). Messages may be localized via `Accept-Language`.

### Example: field validation

HTTP `400`, `errorCode` `VALIDATION_FAILED`:

```json
{
  "success": false,
  "message": "Validation failed for one or more fields",
  "data": null,
  "errorCode": "VALIDATION_FAILED",
  "validationErrors": [
    {
      "field": "title",
      "message": "must not be blank",
      "rejectedValue": ""
    }
  ],
  "timestamp": "2026-11-18T12:00:00Z",
  "path": "/api/v1/ads"
}
```

Through the gateway, `path` reflects the upstream path after the service prefix is stripped.

### Status codes

| HTTP | `errorCode` | Typical cause |
|------|-------------|----------------|
| `400` | `VALIDATION_FAILED` | Bean validation on the request body or constraints |
| `400` | `TYPE_MISMATCH` | Path/query parameter wrong type |
| `400` | `MISSING_PARAMETER` | Missing query parameter or required header |
| `400` | `MALFORMED_JSON` | Unreadable JSON body |
| `404` | `NOT_FOUND` | No matching resource mapping |
| `404` | `ENTITY_NOT_FOUND` | Entity missing |
| `405` | `METHOD_NOT_ALLOWED` | Wrong HTTP method |
| `409` | `CONFLICT` | Data integrity / constraint violation |
| `422` | `VALIDATION_ERROR` | Domain/application validation (including location hierarchy) |
| `422` | `DOMAIN_RULE_VIOLATION` | Illegal status transition or domain rule |
| `403` | `FORBIDDEN` | Authorization denied (for example approve without admin) |
| `500` | `INTERNAL_SERVER_ERROR` | Unhandled failure |

Business exceptions from `BaseException` may use a custom `errorCode` and status from the exception.
