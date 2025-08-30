# JavaScript + JSDoc style (for Bun projects)

This file documents our preferred code-style for Bun-based projects when using plain JavaScript with JSDoc for optional typing and IDE hints. We prefer plain JS + JSDoc over TypeScript in many Bun projects to keep builds simple, reduce tooling friction, and target single-file/executable deployments when possible.

## Philosophy

- Keep runtime simple: prefer shipping a single executable or bundled artifact where possible.
- Use plain JavaScript (ES modules) as the primary language surface.
- Add JSDoc comments to document types and shapes for editors and linters, not to convert the project into a full TypeScript build.
- Prefer Bun-native APIs and runtime features (the global `Bun` object and Bun standard libs) over Node-only libraries when they provide a simpler or smaller deployment surface.

## File layout and extensions

- Use `.js` for all source files.
- Use `.mjs` only for very specific interop needs if the runtime requires it — prefer consistent ESM `.js` modules.
- Keep entrypoints small and focused. Aim for a single entrypoint that can be bundled into one artifact for deployment.

## Module system

- Use ESM (import/export) everywhere. Examples:

  ```javascript
  import http from 'http' // avoid mixing require/import
  ```

- Keep exports explicit and well-documented with JSDoc.

## JSDoc: typing and documentation

- Use JSDoc to document public function signatures, important data shapes, and return types.
- JSDoc is for IDE assistance, lightweight validation, and runtime documentation — not a replacement for compile-time guarantees.

Example:

```javascript
/**
 * Fetches user by id.
 * @param {string} id - user id
 * @returns {Promise<{id: string, name: string}>}
 */
export async function getUser(id) {
  // ...implementation
}
```

- Use typedefs for complex objects:

```javascript
/**
 * @typedef {{
 *   id: string,
 *   name: string,
 *   email?: string
 * }} User
 */

/**
 * @param {User} user
 */
export function formatUser(user) {
  return `${user.name} <${user.email ?? 'no-email'}>`
}
```

## Prefer Bun native APIs

- Where possible, prefer Bun's native/standard APIs to reduce third-party dependencies and to get better build/output sizes and start-up time. Examples include:
  - `Bun.file`, `Bun.write`, `Bun.read` for file helpers
  - `Bun.spawn` / `Bun.run` for subprocesses
  - `Bun.serve` / `fetch` for HTTP servers and client requests
  - Bun's standard timers and other runtime utilities

- When a feature is not provided natively or Bun's API is immature, pick small, well-maintained polyfills that are compatible with Bun and tree-shake well.

## Single-executable / single-artifact deployments

- We prefer targeting a single executable or single bundled JS file for deployments when practical. This simplifies distribution and runtime environment setup.

- Use Bun's bundling or compilation tools to produce single-file artifacts (bun build / bun bundle / bunx as available) or other bundlers that produce a single output.

- Keep runtime configuration external (env vars, small config files) so the artifact is portable.

Deployment checklist:

- [ ] Entry point is a single `index.js` or equivalent.
- [ ] No heavy dev-only build step required at runtime.
- [ ] Avoid runtime-native module installs on the host; bundle or vendor native deps.
- [ ] Ensure licensing and attribution are compatible with bundling.

## Contract (small)

- Inputs: plain JS modules (ESM), JSDoc-annotated public APIs.
- Outputs: runtime artifacts (single JS file or executable), clear runtime error codes and logs.
- Error modes: throw on programmer errors, return typed results (documented via JSDoc) for recoverable failures.
- Success: small, single-file artifact runnable by Bun with minimal environment setup.

## Testing and types

- Keep tests in plain JS; use JSDoc to help with test assertions and mocks.
- Prefer lightweight test runners that work in Bun (or can run in Node if required). Keep tests fast and deterministic.

## Linting and formatting

- Use a shared ESLint config tuned for modern ESM and Bun (turn off Node-specific rules that conflict with Bun globals).
- Use Prettier for formatting. Keep rules conservative to avoid noisy diffs.
- Configure editor settings to recognize JSDoc for completion and hover information.

## Common patterns and examples

- Small utilities: prefer small, single-purpose modules with JSDoc typedefs.
- Public APIs: export documented functions and objects; annotate with JSDoc for callers.
- CLI tools: prefer a single `bin/index.js` entry that can be bundled into one executable artifact.

## Edge cases and notes

- Large codebases that need strict type enforcement may still choose TypeScript. If TypeScript is required, document the cost and run a separate standard that includes build steps and type checks.
- If you must import Node-specific APIs not available in Bun, explicitly document the compatibility layer and test the bundle.

## Quick checklist before committing

- [ ] All new source files use `.js` and ESM import/export.
- [ ] Public APIs documented with JSDoc typedefs and param/return annotations.
- [ ] Depend on Bun-native APIs where practical.
- [ ] Entry point can be bundled into a single artifact.
- [ ] ESLint and Prettier configured and passing.

---

This guide is intentionally concise—if your feature requires stricter typing or build-time guarantees, open a short RFC that captures why TypeScript is necessary and how to keep Bun-friendly deploys.