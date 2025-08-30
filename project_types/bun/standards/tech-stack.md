# Tech Stack

## Context

Global tech stack defaults for Agent OS projects, overridable in project-specific `.agent-os/product/tech-stack.md`.

- Runtime: Bun latest stable
- App Framework: Hono.js for web APIs, Express.js alternative
- Language: TypeScript (strict mode) with Bun's native TypeScript support
- Type System: TypeScript with strict null checks and noImplicitAny
- Primary Database: Azure PostgresSQL Database
- ORM: Drizzle ORM with TypeScript types
- Build Tool: Bun's native bundler
- Import Strategy: ES modules
- Package Manager: Bun
- Node Version: Bun runtime (Node.js compatibility layer)
- CSS Framework: PicoCSS
- UI Components: Custom components (no external libraries)
- Font Provider: Google Fonts
- Font Loading: Self-hosted for performance
- Icons: Bootstrap Icons
- Application Hosting: Azure Container Apps
- Hosting Region: Primary region based on user base
- Database Hosting: Azure PostgreSQL
- Database Backups: Azure automated point-in-time restore
- Asset Storage: Azure Blob Storage
- CI/CD Platform: Azure DevOps or GitHub Actions
- CI/CD Trigger: Push to main/staging branches
- Tests: Bun's native test runner
- Production Environment: main branch
- Test Environment: test branch