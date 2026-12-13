# Backend instructions for new projects

Build a modular Node.js backend with Express, PostgreSQL, Drizzle, JWT authentication via `jsonwebtoken`, and Socket.IO for real-time features. Copy this file to the root of a new backend project as `AGENTS.md`.

## Stack and defaults

- Use a supported Node.js LTS release, strict TypeScript, and native ES modules. Pin the Node and pnpm versions and use them consistently in development, CI, and Docker. Use `pnpm`, commit `pnpm-lock.yaml`, and install with the frozen lockfile in CI and container builds.
- Use Express 5 for HTTP, `drizzle-orm` with `pg` for PostgreSQL, and `drizzle-kit` for migrations. Use `jsonwebtoken` for access tokens and `socket.io` for features that need a live connection. Use Zod for server-side form validation, other untrusted inputs, and startup config. Use ESLint for linting and Vitest for unit tests.
- Run the API and PostgreSQL in Docker Compose for local development. Start with one deployable application and one database. Add a worker, queue, cache, or additional service when a feature or deployment requirement calls for it.

## Feature modules

Group code by business capability so HTTP handlers, socket handlers, business rules, queries, and tests for a feature can be found together. A small feature can start with `projects.routes.ts`, `projects.service.ts`, and `projects.service.test.ts`. Add files as responsibilities emerge. The tree shows a module with persistence and real-time updates.

```text
src/
  main.ts                      # Start and shut down the process
  app/
    create-app.ts              # Build the Express app without listening
    register-modules.ts        # Wire module dependencies and transports
    http/                      # Global middleware and Problem Details responses
    realtime/                  # Socket.IO server setup and connection middleware
  config/
    env.ts                     # Validate and expose typed runtime configuration
  db/
    client.ts                  # Create the shared PostgreSQL pool and Drizzle client
    schema.ts                  # Expose module schemas to Drizzle Kit
  modules/
    projects/
      projects.routes.ts       # HTTP routes and request handlers
      projects.socket.ts       # Socket event handlers when needed
      projects.validation.ts   # Runtime input schemas
      projects.service.ts      # Use cases, permissions, and business rules
      projects.repository.ts   # Drizzle queries for this feature
      projects.schema.ts       # PostgreSQL tables, constraints, and indexes
      projects.service.test.ts # Unit tests beside their source
  shared/
    errors.ts                  # Common error types used across modules
    auth/                      # Token verification and authenticated principal types
drizzle/                       # Versioned SQL migrations and Drizzle metadata
drizzle.config.ts
Dockerfile
compose.yaml
.env.example
```

- **Process and wiring.** `main.ts` owns startup, the HTTP server, and shutdown. Construct dependencies during startup and pass them to module factories. Mount Socket.IO on the same HTTP server as Express when real-time features are needed.
- **Transport.** Route and event handlers validate input, identify the caller, call a use case, and map the result to HTTP or a socket acknowledgment. Split route registration from handlers when the transport file becomes hard to scan.
- **Use cases.** Services enforce permissions and business rules and own the transaction boundary for operations that need one. Keep services callable without Express or Socket.IO objects. Use plain functions and typed inputs and results as the default.
- **Persistence.** Keep Drizzle queries with the owning feature and keep the pool setup in `db/`. Select and map response fields deliberately. Keep database row shapes internal when they include data outside the API contract.
- **Imports.** `app/` composes modules and shared infrastructure. Modules own their data, so a feature that needs another feature’s behavior calls its exported service or contract. Keep those dependencies acyclic. Keep `shared/` free of feature imports and move code there when it has a feature-independent API and multiple consumers.

## HTTP API and errors

- Validate request bodies, params, and query strings at the boundary. Define typed response contracts. Set reasonable body and pagination limits, and return predictable status codes and resource shapes.
- Define Zod schemas for form submissions in the owning module’s `*.validation.ts`. Parse submissions on the server even when the frontend has its own validation. Pass the parsed data to the service. Keep checks that depend on permissions or database state in the service or database.
- Return `422` for a well-formed submission that fails field validation. Map Zod issues to a documented Problem Details extension, such as `errors: [{ path: ["email"], code: "invalid_format", message: "Enter a valid email address." }]`. Preserve nested and array paths so the frontend can attach each message to its field. Use `400` for malformed request bodies.
- Send errors through one Express error middleware registered after the routes and the unmatched-route handler. Let Express 5 forward rejected route and middleware promises. Convert expected domain failures into HTTP responses and log unexpected failures once with a request ID. [Express error handling](https://expressjs.com/en/guide/error-handling/)
- Use RFC 9457 Problem Details (`application/problem+json`) with a stable problem `type`, a safe `title`, and an HTTP status that matches the response. Document any extensions for field errors. Use `401` for missing or invalid credentials, `403` for insufficient permissions, and `409` for resource conflicts. Return a generic response for unexpected `500` errors and keep internal details in server logs. [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)
- Use structured logs with a request ID and useful operation context. Redact credentials, tokens, cookies, database URLs, and sensitive payloads. Validate config during startup and document required variables using placeholders in `.env.example`.

## Authentication and authorization

- Use `jsonwebtoken.verify()` with a configured key and an explicit allowlist of signing algorithms. Require short-lived access tokens with an expiration and valid issuer, audience, and subject. Validate claims before creating a typed principal. Keep keys out of source control and use separate signing material across environments. [JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html) · [jsonwebtoken](https://github.com/auth0/node-jsonwebtoken)
- Accept HTTP access tokens via `Authorization: Bearer`. For Socket.IO, send the token in the handshake auth payload. Use TLS outside local development and keep tokens out of URLs and logs. Apply explicit origin policies to browser-facing HTTP and socket connections.
- Treat token verification as proof of identity. Check permissions, resource ownership, and tenant or workspace membership in the use case for each protected operation. Reuse these rules across HTTP and Socket.IO. Scope database queries by the authorized owner or tenant where applicable.
- Add login, password storage, refresh tokens, and revocation when the project needs to own those flows. If the project stores passwords, use Argon2id and rate-limit authentication attempts. If persistent sessions are required, define refresh rotation, revocation, and client storage before implementing them. [OWASP password storage guidance](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

## PostgreSQL and migrations

- Reuse one PostgreSQL pool per process and size it for the database connection budget across replicas. Use parameterized Drizzle queries. Encode invariants with foreign keys, `NOT NULL`, and unique or check constraints where appropriate. Add indexes for actual query and ordering patterns.
- Use transactions for writes that must succeed together. Pass the transaction handle to every participating query. For concurrent changes, use database constraints or atomic statements to protect invariants. Convert expected constraint failures into meaningful application errors.
- Generate versioned SQL with `pnpm db:generate` (`drizzle-kit generate`), review and commit migrations with their metadata, and apply them with `pnpm db:migrate` (`drizzle-kit migrate`). Test migrations against a disposable PostgreSQL database when the schema changes. Run production migrations once per release through a deploy job. Plan backward-compatible changes when old and new application versions will overlap. [Drizzle migrations](https://orm.drizzle.team/docs/migrations)

## Socket.IO

- Define typed event names, payloads, and acknowledgment results near their owning feature. Validate payloads at runtime and return stable error codes in failed acknowledgments. Socket handlers call the same use cases as HTTP handlers.
- Verify access tokens on connection and authorize each protected event and room join. Derive room membership server-side. Because connection middleware runs once per connection, enforce token expiry for long-lived connections and apply current permissions to protected operations. Document how the client reconnects with fresh credentials. [Socket.IO connection middleware](https://socket.io/docs/v4/middlewares/)
- Publish events after the database commits. Treat PostgreSQL as the source for state the client must recover. Socket.IO defaults to at-most-once delivery, so have clients refetch authoritative state after reconnecting when updates are required. If a feature needs durable event delivery, design persistence, replay, and idempotent handlers for it. [Socket.IO delivery guarantees](https://socket.io/docs/v4/delivery-guarantees/)
- Start with one API instance. When deploying multiple Socket.IO instances, use a compatible shared adapter such as the Redis adapter. Configure sticky sessions at the load balancer if HTTP long-polling is enabled. [Socket.IO adapters](https://socket.io/docs/v4/adapter/)

## Docker and operation

- Provide a `Dockerfile` and `compose.yaml` so `docker compose up --build` can start the local stack. Use an explicit supported PostgreSQL image version, a named data volume, and the Compose service name `db` in the container’s database URL. Publish the API port and keep PostgreSQL private to the Compose network unless direct local access is needed.
- Use a PostgreSQL health check and run migrations after the database becomes healthy. Document a repeatable migration step or use a one-off Compose migration service that must complete before the API starts. [Compose startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- Use a multi-stage production image with the compiled application and runtime dependencies. Run as a non-root user. Keep secrets in runtime configuration and exclude local secrets from the build context.
- Expose a liveness endpoint and a readiness endpoint. Readiness should reflect PostgreSQL connectivity and whether startup or shutdown is in progress. On shutdown, stop accepting new traffic, allow in-flight work a bounded window, then close sockets and the database pool.

## SOLID and readability

- **Single responsibility.** Give each file or function one reason to change. A route handles the HTTP contract, a service handles a use case, and a repository handles persistence.
- **Open/closed.** When a feature has real variations, add a small extension point for them. For example, pass in a notification sender when the same use case must support multiple delivery channels.
- **Liskov substitution.** A replacement implementation should preserve the behavior callers rely on. A repository fake should model missing records and expected failures the same way as the real repository.
- **Interface segregation.** Give callers narrow dependencies. A use case that loads one project only needs the corresponding read operation.
- **Dependency inversion.** Pass in infrastructure dependencies at the app or module boundary. Keep business logic independent of Express, Socket.IO, and Drizzle so it can be read and tested on its own.

Use descriptive names such as `archiveProject` and `workspaceId`. Prefer straightforward control flow and explicit error paths. Extract helpers only when they clarify a responsibility or remove meaningful duplication. Use `unknown` with narrowing, `import type` for type-only dependencies, two-space indentation, and LF line endings. Write comments for the reason behind a decision or a constraint the code has to honor.

## VS Code setup

- Add the applicable extension IDs below to `.vscode/extensions.json` under `recommendations`, preserving existing entries. This lets developers discover the same tools when they open the workspace. [VS Code workspace recommendations](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_workspace-recommended-extensions)
- During setup in VS Code, run `code --list-extensions` in the development environment and profile used for the project. Compare the IDs case-insensitively and run `code --install-extension <publisher.extension>` for each applicable ID that is missing. If the CLI is unavailable, keep the workspace recommendations so developers can review them in the Extensions view. [VS Code CLI](https://code.visualstudio.com/docs/configure/command-line#_working-with-extensions)

| Extension ID | When to install |
| --- | --- |
| `dbaeumer.vscode-eslint` | Inline diagnostics and fixes from the project’s ESLint configuration |
| `vitest.explorer` | Running and debugging Vitest unit tests from VS Code |
| `ms-azuretools.vscode-containers` | Working with the Dockerfile, Compose stack, images, and containers |
| `ms-ossdata.vscode-pgsql` | Inspecting local PostgreSQL schemas or running queries from VS Code |

## Delivery checks

- Provide `pnpm dev`, `pnpm build`, `pnpm start`, `pnpm lint`, `pnpm lint:fix`, `pnpm typecheck`, `pnpm test:unit`, `pnpm db:generate`, and `pnpm db:migrate`. Document Compose startup, migrations, required environment variables, and any HTTP or socket contracts clients need.
- Unit test business rules and permission checks with Vitest. Test expected failures alongside successful paths. Keep unit tests runnable without Docker. Verify changed migrations or database behavior against a disposable PostgreSQL instance. Add an end-to-end suite only when the user explicitly requests one.
- Run lint, typecheck, unit tests, and build before handing off changes. When the runtime setup changes, verify the Compose stack and health endpoint. Before committing project code, run `pnpm lint:fix` and use `<type>: <description>` for the commit message.
