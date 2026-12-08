# Adhub conventions

Follow the patterns already used in this module when adding behavior. Prefer extending an existing slice over inventing a new layout.

## Module layout

Adhub is organized by bounded context (`ad`, `category`, `location`, `search`, `shared`, `bootstrap`). Within a context such as `ad`:

| Layer | Package (example) | Responsibility |
|-------|-------------------|----------------|
| Domain | `ad.domain.model`, `ad.domain.event`, `ad.domain.repository` | Aggregates, value objects, domain events, repository ports |
| Application | `ad.application.command.<name>` | Command + handler + result; orchestration and persistence via ports |
| Application events | `ad.application.event` | Map domain events to integration events and publish |
| API (integration) | `ad.api.event` | Integration event types other modules / messaging consume |
| Infrastructure | `ad.infrastructure.persistence`, `ad.infrastructure.presentation.web` | JPA, web controllers, DTOs, mappers |

Spring Modulith `package-info` files declare module boundaries (see [`ad/package-info.java`](../src/main/java/com/nextbuy/adhub/ad/package-info.java)).

### Commands

- One use case per command package: `AdCreateCommand`, `AdCreateCommandHandler`, `AdCreatedResult`.
- Controllers map web DTOs to commands via a web mapper, call the handler, and map the result to a response DTO.
- Web request/response records stay under `infrastructure.presentation.web.controller.v1.dto`.

### Domain rules

- Status transitions and operation rules for ads live in `AdStatus` / `Ad` and are documented in [`LIFECYCLE.md`](../src/main/java/com/nextbuy/adhub/ad/LIFECYCLE.md). Update that file when the state machine changes.

## HTTP responses

- Controllers return payload DTOs. Adhub wraps successes through response advice and `@SuccessMessage` message keys.
- Failures go through `GlobalExceptionHandler` using the `ApiResponse` envelope: `success`, `message`, `data`, `errorCode`, `validationErrors`, `timestamp`, `path`.
- User-facing messages come from `messages.properties` (and locale variants). Clients may send `Accept-Language` (for example `fa` or `en`).

## Identity and security

- Clients send `Authorization: Bearer <accessToken>` to the gateway.
- Gateway injects `X-User-Id` (and related identity headers). Ad controllers read `X-User-Id` for ownership; they do not trust a client-supplied owner id in the body.
- Admin-only operations use `@PreAuthorize` with roles/permissions (for example approve requires `ROLE_ADMIN` and `AD_APPROVE`).

## Observability

- Prefer letting `platform/observability` manage `X-Correlation-Id`. If the client sends one, it is reused; otherwise a UUID is generated and returned on the response.

## Tests

| Kind | Where | What |
|------|-------|------|
| Unit | `.../unit/...` | Command handlers and services with mocks |
| Slice / controller | `.../slice/...` or `.../controller/...` | MockMvc against the web layer |
| Integration | `.../integration/...` | Testcontainers (Postgres, and others as needed) |

Shared MockMvc helpers and JSON path matchers live in `platform/test` (`ControllerTestBase`, `JsonPaths`, `MockMvcUtils`).
