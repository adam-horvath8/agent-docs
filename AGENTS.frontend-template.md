# Frontend instructions for new projects

Use the Vue, TypeScript, and UI conventions below and organize product code by feature module. Copy this file to the root of a new project as `AGENTS.md`.

## Framework and dependencies

- **Build a Vue 3 SPA with Vite.** Add SSR only if the user explicitly requests it. Use strict TypeScript, Single-File Components, the Composition API, and `<script setup lang="ts">`. For a greenfield project, start with `pnpm create vue@latest` and select TypeScript and ESLint. Add Vue Router when the app has multiple routes.
- **Use TanStack Query (`@tanstack/vue-query`) for SPA server communication.** Add it when the app reads or writes remote application data. A local-only app can use Vue state alone.
- Use `pnpm` for installs and scripts. Commit `pnpm-lock.yaml`, pin the pnpm version in `packageManager`, and use the same compatible Node version in local development and CI. Select Node based on the scaffold and its toolchain requirements.

| Tool | When to add it |
| --- | --- |
| Tailwind CSS 4 and `@tailwindcss/vite` | Default styling setup for a project with a user interface |
| `reka-ui` | A feature needs a dialog, menu, popover, or similar control with accessible keyboard and focus behavior |
| `class-variance-authority` (`cva`) | A shared component exposes meaningful size, intent, or state variants |
| `clsx` and `tailwind-merge` | Components need conditional Tailwind classes and caller overrides. Expose both through one `cn()` helper |
| Pinia | Client-owned state needs to persist across screens or be shared across separate component trees. Use setup stores |
| `@vueuse/core` | An existing browser or reactive composable solves a feature’s problem |
| Zod | A form or external data boundary needs runtime schema validation |
| `Intl` and Day.js | Use built-in `Intl` for formatting. Add Day.js for date calculations or timezone workflows that need it |
| Vitest and Vue Test Utils | Use Vitest for unit tests. Use Vue Test Utils when a unit test mounts a Vue component |
| MSW | Tests need to simulate HTTP responses at the network boundary |
| Playwright | The user explicitly requests end-to-end tests |

Install dependencies as features need them, including libraries for editors, math, charting, animation, and media. Keep dependency versions compatible with the project’s toolchain.

## Feature modules

Keep application code under `src/` and use `@/` as its import alias. Group code by product area under `modules/` so a feature change can be traced from its page to its API calls and tests in one place.

A small `projects` module can start with `modules/projects/ProjectsPage.vue` and `modules/projects/ProjectList.vue`. Add a composable when the feature needs a reactive workflow with its own responsibility. Add an `api/` folder when the module calls a backend, and a store when client-owned state needs to be shared across screens. The tree shows how the module can grow.

```text
src/
  main.ts                    # Mount the Vue application
  app/
    App.vue                  # Root view and global overlays
    router/                  # Route registration and app-wide guards
    layouts/                 # App shells for groups of routes
    plugins/                 # Setup for app-wide integrations when needed
  modules/
    projects/
      pages/ProjectsPage.vue # Route-level screen
      components/ProjectList.vue
      composables/useProjects.ts
      api/projects.ts        # Typed endpoint functions
      api/projects.test.ts   # Unit test beside its source
      stores/                # Feature-owned Pinia stores when needed
      types.ts               # Contracts used across this module
  shared/
    ui/                      # App-agnostic components and styled Reka UI wrappers
    api/client.ts            # Shared HTTP transport
    composables/             # Reusable behavior such as useToast()
    utils/                   # Pure helpers such as cn()
    styles/                  # Tailwind entry, tokens, and base styles
    assets/                  # Imported assets used across modules
public/                      # Files served at stable URLs
tests/
  support/                   # Shared test setup and fixtures when needed
  e2e/                       # Add only when the user requests E2E tests
```

- Register routes in `app/router/` and lazy-load module pages. If the route table grows, let modules declare their own `routes.ts` and compose those records in `app/router/`. Keep layout selection and app-wide navigation rules in `app/`.
- Pages read route inputs and compose screens. Feature components render state and emit user intent through typed props and events. Composables coordinate reactive workflows and call typed endpoint functions. For example, `ProjectsPage.vue` calls `useProjects.ts` and passes its data to `ProjectList.vue`. The composable calls `projects.ts`, which uses the shared HTTP client.
- Keep feature-owned components, API calls, schemas, types, assets, and state together. Colocate single-use code with its consumer. Add subfolders when there are enough related files to group, starting with a few files in a small module.
- App code can import modules and shared code. Modules can import shared code. Keep `shared/` independent of app and module code. If two features need to work together, prefer composing them at the page or app level through props and events. When a module must depend on another, import only the exports that module exposes through its `index.ts` and keep dependencies acyclic. Add that entry point when another module needs it.
- Use PascalCase for `.vue` files and `useX` for composables and exported store functions. Use lowercase, kebab-case names for module folders. Move code into `shared/` when multiple modules need the same behavior and the code has a feature-independent API.

## Data flow in Vue SPA

1. **Transport** lives in `shared/api/client.ts`. Start with native `fetch` behind a small shared client that handles the base URL, required credentials or headers, response parsing, and consistent HTTP errors. Support `AbortSignal` and handle endpoints with empty responses. Feature endpoint functions live in the owning module’s `api/` folder, accept typed inputs, and return typed results. Keep endpoint functions callable without Vue. Validate external data where the contract needs runtime checks.
2. **Server state** lives in TanStack Query. Install `VueQueryPlugin` once during app setup. Use `useQuery` for reads and `useMutation` for writes behind feature composables. Build serializable query keys from the resource and every input that changes the response, such as ID, filters, pagination, or workspace. Keep reactive inputs reactive and use `enabled` when a required input is missing. Pass the query’s abort signal to the HTTP client. Keep shared query keys near the feature so reads and writes reference the same keys. [TanStack Query Vue reactivity](https://tanstack.com/query/latest/docs/framework/vue/reactivity)
3. **Server updates** go through mutations. Invalidate related lists and detail queries after a successful write, or update the specific cache entry when the server returns its authoritative value. Choose freshness and retry policies based on the endpoint. Scope identity-dependent data by user or workspace as needed and clear or remove private cached data on logout or account changes.
4. **Client state** belongs with its owner. Use component refs for local UI, route query parameters for shareable filters and pagination, and Pinia setup stores for shared client state such as preferences or a draft that spans screens. Keep cached responses and server-backed lists in TanStack Query to avoid duplicated state.
5. **Screen state** belongs with the feature. Render initial loading, empty, error, and success states. Follow the fetch error policy below when a request fails.

For Vue Router history mode, configure the host to serve `index.html` for client routes and verify that a direct visit or refresh on a nested route works. Keep environment values exposed to the SPA public and keep secrets and authorization enforcement on the backend.

## Fetch error handling

- **Normalize failures in `shared/api/client.ts`.** Native `fetch` resolves when a server returns an HTTP error, so check `response.ok`. Throw a typed error that distinguishes HTTP errors, network failures, timeouts, and invalid responses. Preserve the HTTP status when an error body is missing, HTML, or malformed. Keep caller cancellation recognizable so canceled requests stay silent. [MDN Fetch reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch)
- **Use the backend’s error contract.** For a new JSON API whose contract you control, use RFC 9457 Problem Details (`application/problem+json`). Map existing APIs’ documented error shapes into the same client error type. Branch on HTTP status, problem `type`, or a documented code. Parse field errors only when the API defines them. Show app-authored messages and keep raw response bodies and internal diagnostics out of the UI. [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html)
- **Let TanStack Query own retries for server state.** Allow a small number of retries with backoff for safe reads that fail due to a network error, timeout, or temporary server failure. For rate limiting (`429`), honor `Retry-After` when provided and retry only if the feature supports waiting. Skip retries for cancellation, invalid responses, and errors the user must resolve. Keep automatic mutation retries off unless the backend guarantees the write can be repeated safely. [Query retries](https://tanstack.com/query/latest/docs/framework/vue/guides/query-retries) · [Mutation retries](https://tanstack.com/query/latest/docs/framework/vue/guides/mutations)
- **Handle session failures centrally when the app has authentication.** Route `401` responses from protected endpoints to the session handler. If the API supports refresh, share one refresh attempt across concurrent failures and replay eligible requests at most once after success. If refresh is unavailable or fails, clear the session and its private cache and route to sign-in. Handle sign-in failures in the form. Show `403` as a permission error and keep the session active.
- **Show one useful message at the point of action.** Let query functions throw. If an initial read fails and there is no cached data, show an inline error with Retry when useful. Keep existing data visible if a background refetch fails. For mutations, show documented validation errors beside their fields and use one inline message or toast for other actionable failures. Keep request code independent of UI feedback.

## SOLID and readable code

Apply SOLID to Vue components, composables, and plain TypeScript functions. Start with the simplest implementation that makes the responsibilities clear. Add an abstraction when it gives callers a meaningful boundary or supports a real variation.

- **Single responsibility.** Give each file one clear reason to change. A page composes the screen, a query composable manages server state, and an endpoint function handles the API contract. Keep code that changes for the same reason together.
- **Open/closed.** Extend shared components through typed props, slots, or composition when callers need a new variation. For example, a dialog can expose a footer slot so a feature can add its own actions without changing the dialog’s behavior.
- **Liskov substitution.** Implementations that share a contract should behave consistently for callers. If a mock API client replaces the real one, preserve the return shape and error behavior that the feature relies on.
- **Interface segregation.** Give callers narrow contracts. A project list item can receive the fields it renders and emit a typed selection event. Keep unrelated form actions and app state out of its props.
- **Dependency inversion.** Keep business rules independent of UI and infrastructure. When a workflow needs a replaceable dependency, pass in the narrow function or interface it uses, such as `saveProject`. Use direct imports for stable utilities and keep the wiring close to the feature’s entry point.

Use names that describe what values hold and what actions do, such as `selectedProjectId` and `archiveProject`. Prefer straightforward control flow and intermediate variables when they clarify a condition. Extract code when the new name explains a distinct responsibility or removes meaningful duplication. Use comments for the reason behind a decision or a constraint the code has to honor.

## Vue, TypeScript, and styling conventions

- Use explicit imports from Vue, Vue Router, and project modules.
- Use strict TypeScript, `import type` for type-only dependencies, and typed `defineProps` and `defineEmits`. Use `unknown` with narrowing for uncertain input. Keep the lint rule against explicit `any` enabled. Keep two-space indentation and LF line endings.
- Use standard Tailwind utility classes, the 4px spacing scale, and shared CSS tokens for colors, spacing, typography, and radius. Use `cn()` for conditional classes and caller overrides, and add custom merge groups only for tokens that need them. Keep class strings discoverable by Tailwind and use `cva` for variants that form part of a component’s public API.
- Use native elements for simple interactions. Wrap Reka UI primitives in `shared/ui/` when the app needs consistent styling or a shared component API. Preserve their accessible names, keyboard behavior, and focus management. Use a typed `variant` or `size` prop where shared components need one.

## Animations and transitions

- Start with Tailwind utilities or component CSS for hover, focus, selected, and loading states. Specify the properties that should transition, such as with `transition-colors`, `transition-opacity`, or `transition-transform`. Prefer opacity and transforms for movement and fades. Use brief, consistent timings for everyday feedback and reserve spring-like easing for deliberate emphasis. [Tailwind transition utilities](https://tailwindcss.com/docs/transition-property)
- Use Vue `<Transition>` for single elements entering or leaving, such as panels or overlays. Use `<TransitionGroup>` for toast stacks and lists that insert, remove, or reorder items. Give list items stable keys from their data. Keep one-off transition classes near the component. When multiple components need the same fade, slide, or scale, share a small transition preset with explicit enter, leave, and optional move classes. [Vue Transition](https://vuejs.org/guide/built-ins/transition.html) · [Vue TransitionGroup](https://vuejs.org/guide/built-ins/transition-group.html)
- Put reusable CSS keyframes in `shared/styles/animations.css` and import it from the Tailwind entry when needed. Use Tailwind 4 `@theme` animation tokens for named `animate-*` utilities. Keep feature-specific effects with their feature. Add a motion library only when the feature needs capabilities such as coordinated timelines, springs, or gesture-driven motion. [Tailwind animation utilities](https://tailwindcss.com/docs/animation)
- For an accordion or panel that must animate its layout, use the UI primitive’s content-size support or a focused Vue transition wrapper. When dimensions must be measured, contain the measurement and cleanup in that wrapper. Handle cancellation and rapid toggles, clear temporary inline styles, and release animation frames, listeners, or timers when the effect ends or the component unmounts.
- Respect `prefers-reduced-motion` with `motion-safe:`, `motion-reduce:`, or a CSS media query. Skip nonessential movement, viewport reveals, and smooth scrolling under reduced motion. Show the final state immediately, including when a JavaScript transition is skipped. Keep content, focus, and interactions functional without waiting for an animation. [Tailwind reduced-motion variants](https://tailwindcss.com/docs/animation#supporting-reduced-motion)

## VS Code setup

- Add the applicable extension IDs below to `.vscode/extensions.json` under `recommendations`, preserving existing entries. This lets developers discover the same tools when they open the workspace. [VS Code workspace recommendations](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#_workspace-recommended-extensions)
- During setup in VS Code, run `code --list-extensions` in the development environment and profile used for the project. Compare the IDs case-insensitively and run `code --install-extension <publisher.extension>` for each applicable ID that is missing. If the CLI is unavailable, keep the workspace recommendations so developers can review them in the Extensions view. [VS Code CLI](https://code.visualstudio.com/docs/configure/command-line#_working-with-extensions)

| Extension ID | When to install |
| --- | --- |
| `Vue.volar` | Vue Single-File Component language support, type diagnostics, and navigation |
| `dbaeumer.vscode-eslint` | Inline diagnostics and fixes from the project’s ESLint configuration |
| `bradlc.vscode-tailwindcss` | Tailwind class completion and diagnostics when Tailwind is configured |
| `vitest.explorer` | Running and debugging Vitest unit tests from VS Code |

## Delivery checks

- Start with one complete feature path and add abstractions when they solve a concrete need. Keep configuration, startup commands, and required environment variables discoverable in the README. Use an `.env.example` with public example values or placeholders when configuration is required.
- Provide `pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm lint:fix`, and `pnpm typecheck`. Use `vue-tsc` for type checking. Run lint, typecheck, and build before handing off changes.
- **Unit tests are the default.** Provide `pnpm test:unit` with `vitest run`. Put `*.test.ts` files beside their source under `src/` and scope Vitest to those files. Use Vue Test Utils in a DOM test environment to verify rendered output and emitted events. Run the relevant unit tests before handing off changes.
- **Add E2E tests only when the user explicitly requests them.** Use Playwright with `pnpm test:e2e` and place specs in `tests/e2e/`. If the project needs a `pnpm test` command, use it as an umbrella for the configured suites.
- For commits, run `pnpm lint:fix` and use `<type>: <description>`, such as `feat: add project dashboard`.
