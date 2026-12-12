# Advanced User Management System

An ASP.NET Core reference application exploring authentication, user lifecycle management, OTP workflows, caching and integration testing. This repository is a development demonstration and has not been certified for production use.

## Architecture

```mermaid
flowchart LR
  A[API controllers] --> F[Feature services]
  F --> C[Contracts]
  F --> P[Persistence / PostgreSQL]
  F --> R[Redis cache]
  F --> M[SMTP email]
```

| Directory | Responsibility |
| --- | --- |
| src/UMS.Api | HTTP controllers, DTOs, dependency registration |
| src/UMS.Contracts | Service contracts and domain types |
| src/UMS.Features | Authentication, user, OTP, cache and email services |
| src/UMS.Persistence | Database context and migrations |
| spec/UMS.Integration.Spec | Behaviour-driven integration specifications |
| tests/UMS.Integration | Integration test project |

## Development setup

Inspect the target frameworks in the project files and install a compatible SDK. Dockerfile and docker-compose.yml are available for local infrastructure; review their configuration before running them.

Supply development-only database, Redis, JWT, Google authentication and SMTP configuration using local environment variables or an appropriate secret store. Do not commit real credentials or use a production identity provider for demonstration.

From the repository root:

```sh
dotnet restore UserSystem.sln
dotnet build UserSystem.sln
dotnet test UserSystem.sln
```

The integration tests require their configured dependencies. Review the test fixture and use isolated infrastructure. Successful execution has not been verified in this documentation refresh.

## Engineering priorities

- Validate authentication and OTP lifecycle against explicit security requirements.
- Review runtime artefacts and configuration hygiene.
- Exercise integration tests against disposable dependencies.
- Establish CI and dependency checks.
- Document failure modes and operational constraints before any deployment.

Do not expose this development application to untrusted traffic until a full security review and validation are complete.

## Hardening progress

OTP generation now uses a cryptographic random number generator; CORS executes before authentication and authorization. These changes do not establish secure OTP lifecycle or production readiness. See [validation roadmap](docs/security-validation.md) for remaining work. Execution of integration tests is pending.
