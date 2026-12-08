# Platform libraries

Shared libraries for Nextbuy services (not a runnable app).

| Artifact | Role |
|----------|------|
| **bom** | Dependency versions |
| **observability** | `X-Correlation-Id` filter and MDC logging |
| **test** | MockMvc helpers and JSON path matchers (`ControllerTestBase`, `JsonPaths`, `MockMvcUtils`) |

Correlation: if the client sends `X-Correlation-Id`, it is reused; otherwise a UUID is generated and returned on the response.
