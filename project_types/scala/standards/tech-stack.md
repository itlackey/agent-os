# Tech Stack

## Context

Tech stack for Scala web API projects using Play Framework, overridable in project-specific `.agent-os/product/tech-stack.md`.

- Framework: Play Framework 2.9.5
- Language: Scala 2.13.x
- Type System: Native Scala type system with strong typing
- Primary Database: PostgreSQL 15+
- Database Access: Play Database (evolution migrations)
- JSON Library: Play JSON (built-in)
- Build Tool: sbt (Scala Build Tool)
- Dependency Management: sbt with ivy resolution
- Java Version: OpenJDK 17 LTS
- HTTP Client: Play WS (WebServices) or Akka HTTP client
- Validation: Play Framework validators
- Configuration: Lightbend Config (Typesafe Config)
- Logging: Logback with SLF4J
- Testing Framework: ScalaTest with Play test helpers
- API Documentation: OpenAPI 3.0 with Swagger UI
- Authentication: Play Framework security or JWT
- Caching: Play Cache API with Redis or Caffeine
- Application Hosting: Docker containers on Azure Container Apps or AWS ECS
- Hosting Region: Primary region based on user base
- Database Hosting: Azure Database for PostgreSQL or AWS RDS
- Database Migrations: Play Evolutions
- Database Connection Pooling: HikariCP
- Asset Storage: Azure Blob Storage or AWS S3
- CI/CD Platform: GitHub Actions or Azure DevOps
- CI/CD Trigger: Push to main/develop branches
- Tests: Unit, integration, and API tests before deployment
- Production Environment: main branch
- Staging Environment: develop branch
- Local Development: Docker Compose for database
