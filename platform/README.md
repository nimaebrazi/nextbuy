# Platform

Shared libraries for Nextbuy services (not a runnable app). Version alignment, request correlation, and test utilities live here.

## Artifacts

| Artifact | Role |
|----------|------|
| **bom** | Dependency versions for Nextbuy modules |
| **observability** | `X-Correlation-Id` filter and MDC logging |
| **test** | MockMvc helpers (`ControllerTestBase`, `JsonPaths`, `MockMvcUtils`) |

If a client sends `X-Correlation-Id`, it is reused; otherwise a UUID is generated and returned on the response.

## Docs

- [Platform notes](docs/README.md)
- [Workspace architecture](../docs/architecture.md)
- [Local development](../docs/local-development.md)
