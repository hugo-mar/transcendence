# Transcendence — 42Bet

**Full-stack team project · My role: Project Manager & Backend Developer**  
42 Lisboa | June–December 2026

42Bet is an educational web application combining real-time cryptocurrency price prediction, using virtual currency, with a community discussion forum. It was developed by a team of five as the final project of the 42 Common Core.

This repository is a personal portfolio mirror of the [original team repository](https://github.com/dsteiger42/Transcendence). The original commit history and contributors are preserved. This README focuses on my individual responsibilities; the [original team README](TEAM_README.md) describes the complete application, architecture, installation and contributions of all team members.

## My contributions

I was responsible for the forum backend, content moderation and the Public Admin API, working with the team on authentication, authorization, database design and integration. As Project Manager, I also contributed to planning and task distribution.

| Area | Work |
| --- | --- |
| Forum | REST endpoints for posts, comments and reports; validation, ownership checks and content visibility rules |
| Advanced search | Case-insensitive text search, author and date filters, sorting, pagination and response metadata |
| Moderation | Rule-based automatic analysis, human review workflows, report resolution and audit logs |
| Access control | Integration with JWT authentication and role-based authorization for protected operations |
| Public Admin API | Eight administrative REST endpoints, API-key authentication, Swagger/OpenAPI and integration with rate limiting |
| Data integrity | Prisma models, relational constraints and migrations for forum and moderation data |
| Collaboration | Planning, feature branches, pull requests, documentation and frontend/backend integration |

## Technical stack

**My backend work:** TypeScript, Node.js, NestJS, REST APIs, Prisma ORM, PostgreSQL, Redis, Passport JWT, Swagger/OpenAPI, Git and Docker Compose.

**Shared application architecture:** React, WebSockets (Socket.IO), Nginx, TLS, ModSecurity/OWASP CRS, HashiCorp Vault, Prometheus, Grafana and ELK. These were team-wide technologies, not all my individual implementations.

## Engineering highlights

### 1. Forum and access control

The challenge was to let authenticated users publish and discuss content while ensuring that actions were authorized on the server, rather than relying on the frontend.

- Implemented CRUD operations for posts and comments, including ownership checks and restrictions on editing removed content.
- Integrated the existing JWT authentication system and a database-backed `RolesGuard` with the `USER`, `MODERATOR` and `ADMIN` roles. User identity is derived from the authenticated request rather than supplied by the client.
- Implemented reporting workflows, including validation of report targets and checks for duplicate pending reports.
- Developed advanced search using dynamically composed Prisma filters and paginated responses with total counts.

[Forum source code](backend/src/forum/) · [Forum API documentation](backend/src/forum/README.md) · [Roles guard](backend/src/auth/roles.guard.ts)

### 2. Automatic and manual moderation

I designed a workflow that distinguishes content requiring no intervention from content requiring human review or outright rejection. The automatic component uses deterministic rules, not an AI model.

- Analyzes text for indicators of scams, spam, abuse, links and excessive capitalization or repetition; returns a decision, score and reasons.
- Applies moderation on both creation and editing of posts and comments.
- Stores approved content as visible and flagged content as pending; rejects content that exceeds the rejection threshold.
- Supports moderator review of pending content, report resolution and audit records of moderation actions.
- Refactored the initial moderation architecture into separate `AutomaticModerationService` and `ManualModerationService` components, separating text analysis from database-backed review workflows.

[Automatic moderation](backend/src/moderation/automatic-moderation.service.ts) · [Manual moderation](backend/src/moderation/manual-moderation.service.ts)

### 3. Public Admin API

I implemented a separate REST interface for external administrative clients. Instead of duplicating business logic, the API delegates to existing user, forum and moderation services.

- Protected the API using an `X-API-Key` guard, separate from the JWT-based frontend interface.
- Resolved the configured administrator from the database for operations requiring an application user identity, avoiding a hardcoded user ID.
- Implemented eight endpoints covering user listing, role updates, moderation reports, pending content, audit logs and administrative post creation/deletion.
- Added interactive Swagger/OpenAPI documentation and a command-line demonstration and integration test script.
- Integrated Redis-backed rate limiting alongside the team's Nginx rate limiting and Vault-based secret configuration.

[Public API source code](backend/src/public-api/) · [API documentation](backend/src/public-api/README.md) · [Integration test script](scripts/tests/test-public-api.sh)

### 4. Database design and integrity

Used Prisma and PostgreSQL to model relationships between users, posts, comments, reports and moderation logs. An important design consideration was how account or content deletion should affect related records.

The final schema uses cascading deletion for user-owned posts and comments and `SET NULL` for the moderator reference in moderation logs, allowing those logs to survive deletion of the moderator's account. This illustrates the difference between dependent application data and historical audit records.

[Prisma schema](backend/prisma/schema.prisma) · [Migration history](backend/prisma/migrations/)

## Architecture of my backend modules

```mermaid
flowchart LR
    UI[Application frontend] --> JWT[JWT authentication]
    JWT --> Forum[Forum controller]
    Forum --> RBAC[Role and ownership checks]
    RBAC --> FS[Forum service]
    RBAC --> MM[Manual moderation service]
    Client[External admin client] --> Key[API-key authentication]
    Key --> Limit[Rate limiting]
    Limit --> API[Public Admin API controller]
    API --> FS
    API --> MM
    API --> Users[Users service]
    FS --> AM[Automatic moderation service]
    FS --> Redis[(Redis)]
    Limit --> Redis
    FS --> Prisma[Prisma ORM]
    MM --> Prisma
    Users --> Prisma
    Prisma --> PG[(PostgreSQL)]
```

This is a simplified conceptual view of the application modules, not a complete request sequence or deployment diagram. The full infrastructure architecture is documented in the [team README](TEAM_README.md).

## Testing and validation

The project includes command-line scripts for exercising the running application, including:

- [Public Admin API tests](scripts/tests/test-public-api.sh): API-key authentication, administrative endpoints and rate-limiting behavior. The API documentation records a successful integration test run.
- [Forum tests](scripts/tests/test-forum.sh): forum integration, WAF behavior and date filtering.

During development I used `curl`, Swagger UI and NestJS builds to develop and inspect API behavior. The Public Admin API demonstration script was also part of my work. The test suite and security hardening evolved through contributions from several team members; I do not claim sole authorship of the final tests or infrastructure.

## Development history

Selected pull requests documenting my individual work in the original repository:

| Pull request | Contribution |
| --- | --- |
| [#35](https://github.com/dsteiger42/Transcendence/pull/35) | Forum authentication, roles and moderation permissions |
| [#43](https://github.com/dsteiger42/Transcendence/pull/43) | Advanced post search |
| [#55](https://github.com/dsteiger42/Transcendence/pull/55) | Refactoring and simplification of the moderation architecture |

The Public Admin API was developed in August 2026, followed by integration, refactoring, review and preparation for the final project evaluation.

## Running the project

See the [original team README](TEAM_README.md#instructions) for prerequisites, environment configuration, startup, test commands and service URLs. This is a local educational project, not a production financial service. Its currency is virtual; no real-money betting is intended.

## Team and credits

Developed as part of the 42 curriculum by **mcarepa-, hugo-mar, pesilva-, raamorim and dsteiger**. All contributors retain credit for their work.

- Hugo Dias — Project Manager; forum, moderation and Public Admin API backend.
- Rafael Matos — Technical Lead / Architect; infrastructure, deployment, security and operations.
- Pedro Silva — Backend core, authentication, user management and live price feed.
- Duarte Araujo — Product Owner and frontend development.
- Miguel Dias — Betting engine, analytics, project audit and related improvements.

See the [original team repository](https://github.com/dsteiger42/Transcendence) and [team documentation](TEAM_README.md) for the full allocation of responsibilities and shared contributions.
