# Gateway API overview

Call the **gateway**, not passport or adhub directly.

- Base URL (local): `http://localhost:8080`
- Paths keep the service prefix: `/passport/...` or `/adhub/...`

Routes are configured in [`GatewayRouteConfiguration`](../src/main/java/com/nextbuy/gateway/config/GatewayRouteConfiguration.java).

## Authentication

| Kind | How |
|------|-----|
| Public | No `Authorization` header — login, register, refresh-token |
| Bearer | `Authorization: Bearer <accessToken>` — profile, logout, ads |

The gateway validates the access JWT on secured routes and forwards identity as headers to upstream services. Clients do not set `X-User-Id` themselves when going through the gateway.

## Common headers

| Header | When | Purpose |
|--------|------|---------|
| `Authorization` | Secured routes | `Bearer` access token |
| `Content-Type` | Bodies | `application/json` |
| `Accept-Language` | Optional | Localized messages (for example `en`, `fa`) |
| `X-Correlation-Id` | Optional | Trace id; echoed on the response if omitted a new one is created |

## Response envelope

Success and failure use the same JSON shape (`ApiResponse`):

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {},
  "errorCode": null,
  "validationErrors": null,
  "timestamp": "2026-11-18T12:00:00Z",
  "path": null
}
```

| Field | Meaning |
|-------|---------|
| `success` | `true` on success, `false` on failure |
| `message` | Human-readable summary (may be localized) |
| `data` | Payload object, or `null` |
| `errorCode` | Machine-readable code on failure |
| `validationErrors` | Optional list of `{ field, message, rejectedValue }` |
| `timestamp` | Response time (ISO-8601) |
| `path` | Request path on many error responses |

Per-service status codes live with each service’s API doc.

## Endpoint index

| Area | Doc |
|------|-----|
| Auth (passport) | [passport/docs/api.md](../../passport/docs/api.md) |
| Ads (adhub) | [adhub/docs/api.md](../../adhub/docs/api.md) |
