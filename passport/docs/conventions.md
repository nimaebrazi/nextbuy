# Passport conventions

Passport is flatter than adhub: controller → service → repository. New auth endpoints should stay consistent with that layout and return the same `ApiResponse` envelope (`success`, `message`, `data`, `errorCode`, `validationErrors`, `timestamp`, `path`).

## HTTP and security

- Public routes: register, login, refresh-token (and actuator health).
- Secured routes: profile, logout — require a bearer access token at the gateway.
- Login is rate-limited (Bucket4j + Redis) before credentials are checked.
- User-facing business errors use `BusinessException` with an `errorCode` and HTTP status.

## Tests

| Kind | Where | What |
|------|-------|------|
| Unit | `.../unit/...` | Services with mocks |
| Slice / controller | `.../slice/...` | MockMvc against the web layer |

Shared MockMvc helpers live in `platform/test` (`ControllerTestBase`, `JsonPaths`, `MockMvcUtils`).
