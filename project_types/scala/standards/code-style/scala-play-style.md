# Scala Play Framework 2.9.5 — Concise REST API Style Guide

Purpose: short, opinionated guidance for building JSON REST APIs with Play Framework 2.9.5 and Scala 2.13. Keep guidance terse and focused on conventions and must-do practices.

## Project & Package Layout

- Use Play’s default layout and group code by responsibility: `controllers`, `services`, `repositories`, `models`, `dto`, `validators`, `utils`.
- Keep controllers thin; put business logic in services and persistence in repositories.

## Controllers

- Controllers parse/validate requests, call services, and map results to HTTP responses.
- Use constructor injection and prefer typed Actions. Do not contain heavy business logic.
- Validate early and return appropriate HTTP codes (400, 401/403, 404, 409, 500).
- Version APIs in routes (e.g., `/api/v1/...`) and prefer explicit parameter types.

## DTOs & JSON

- Use explicit DTOs for requests/responses. Do not expose internal domain models directly.
- Centralize Play JSON `Reads`/`Writes` and map validation errors to a consistent `ErrorResponse` shape.

## Services & Persistence

- Services implement business rules, orchestrate transactions, and return typed results (prefer `Either`/ADTs over exceptions for domain errors).
- Repositories handle I/O and return `Future`s. Keep side effects at the edges.

## Errors & Validation

- Use a global error handler to produce uniform JSON errors. Include machine-readable codes and optional field-level details for validation failures.
- Prefer typed error results in service signatures instead of throwing exceptions for normal domain errors.

## Concurrency & Performance

- Use `Future` with an appropriate `ExecutionContext`; avoid blocking the default dispatcher.
- Support pagination, streaming, and batching for large data sets. Cap page sizes and request body sizes.

## Security

- Enforce authentication and authorization (e.g., JWT for APIs). Apply strict CORS and security headers.
- Sanitize inputs and never log secrets. Use secure defaults for headers and request limits.

## OpenAPI / Swagger

- Add concise OpenAPI annotations on controllers and DTOs to generate accurate specs.
- Serve an OpenAPI spec endpoint and a minimal Swagger UI. Keep examples realistic and small.

## Testing

- Unit test controllers and services in isolation. Use integration tests for routing and persistence with an in-memory DB in CI.
- Include smoke/performance checks for critical endpoints in CI.

## Observability

- Emit structured logs with request IDs and context. Expose health and metrics endpoints and integrate with monitoring (Prometheus/Grafana).

## Build & Versioning

- Target Scala 2.13 and Play 2.9.5. Pin dependency versions and keep `build.sbt` minimal.

## Naming & Style

- Consistent naming: `XxxController`, `XxxService`, `XxxRepository`, `XxxRequest`/`XxxResponse`.
- Favor immutability, small functions, and clear types.

## Quick Checklist

- Controllers orchestrate; services contain logic; repositories persist.
- DTOs at boundaries; centralized JSON formats and error mapping.
- Annotated OpenAPI + served spec/UI.
- Unit + integration tests; secure default configuration.

