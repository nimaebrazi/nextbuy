# Auth API

All paths are relative to the gateway base URL. Upstream service path after prefix strip is `/api/v1/...` on passport.

See also the gateway [API overview](../../gateway/docs/api.md).

Login is rate-limited by IP and by user (Bucket4j + Redis). Exceeding the limit returns an error without authenticating.

## Tokens

| Token | Type | Use |
|-------|------|-----|
| Access token | JWT | Send as `Authorization: Bearer` on secured routes; short-lived |
| Refresh token | Opaque string | Stored in Redis; used only with `/refresh-token` and `/logout` |

Expiry values are configured on passport (`jwt.access-token-expiry`, `jwt.refresh-token-expiry` in seconds).

---

## `POST /passport/api/v1/register`

Creates a user and returns tokens.

**Auth:** public

**Request body**

| Field | Type | Rules |
|-------|------|--------|
| `email` | string | Required, valid email |
| `password` | string | Required |

```json
{
  "email": "user@example.com",
  "password": "<password>"
}
```

**Success `data`**

```json
{
  "accessToken": "<access-token>",
  "refreshToken": "<refresh-token>"
}
```

Duplicate email fails with a business error (for example `EMAIL_ALREADY_EXISTS`).

---

## `POST /passport/api/v1/login`

**Auth:** public (rate-limited)

**Request body**

| Field | Type | Rules |
|-------|------|--------|
| `email` | string | Required |
| `password` | string | Required |

```json
{
  "email": "user@example.com",
  "password": "<password>"
}
```

**Success `data`**

```json
{
  "accessToken": "<access-token>",
  "refreshToken": "<refresh-token>"
}
```

Invalid credentials return `401` with `INVALID_CREDENTIALS`.

---

## `POST /passport/api/v1/refresh-token`

Issues a new access (and refresh) token pair.

**Auth:** public (refresh token in body)

**Request body**

| Field | Type | Rules |
|-------|------|--------|
| `refreshToken` | string | Required |

```json
{
  "refreshToken": "<refresh-token>"
}
```

**Success `data`:** same shape as login (`accessToken`, `refreshToken`).

---

## `POST /passport/api/v1/logout`

Revokes the given refresh token.

**Auth:** bearer (gateway secured route)

**Request body**

```json
{
  "refreshToken": "<refresh-token>"
}
```

**Success `data`:** `null`

---

## `GET /passport/api/v1/profile`

**Auth:** bearer

**Success `data`**

```json
{
  "id": 1,
  "email": "user@example.com"
}
```

Missing authentication returns `401` with `AUTHENTICATION_REQUIRED`.

---

## Errors

Errors use the same envelope as successes (`success: false`), except login rate limiting (below).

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
      "field": "email",
      "message": "must not be blank",
      "rejectedValue": ""
    }
  ],
  "timestamp": "2026-11-18T12:00:00Z",
  "path": "/api/v1/login"
}
```

Through the gateway, `path` reflects the upstream path after the service prefix is stripped.

### Status codes

| HTTP | `errorCode` | Typical cause |
|------|-------------|----------------|
| `400` | `VALIDATION_FAILED` | Request body validation |
| `401` | `INVALID_CREDENTIALS` | Bad email or password |
| `401` | `AUTHENTICATION_FAILED` | Other authentication failure |
| `401` | `AUTHENTICATION_REQUIRED` | Missing or invalid auth on a secured route |
| `403` | `ACCESS_DENIED` | Authenticated but not allowed |
| `404` | `NOT_FOUND` | Unknown path |
| `405` | `METHOD_NOT_ALLOWED` | Wrong HTTP method |
| `409` | `CONFLICT` | Constraint violation |
| custom | e.g. `EMAIL_ALREADY_EXISTS` | Business rule via `BusinessException` |

Login rate limiting may reject excess attempts before credentials are checked (Redis / Bucket4j). Blocked login returns HTTP `429` with `Retry-After` and a compact body (not the full `ApiResponse` envelope):

```json
{
  "code": "TOO_MANY_REQUESTS",
  "message": "Too many attempts. Try again in 10 seconds."
}
```

Security filter failures are written by `SecurityErrorResponseWriter` with the same `ApiResponse` failure shape (`AUTHENTICATION_REQUIRED`, `ACCESS_DENIED`).
