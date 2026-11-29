---
name: clearerr
description: Adopt and enforce structured error envelopes in TypeScript projects. Use when the user asks to add structured errors, replace bare `throw new Error`, register error codes, scan throw sites, set up a Clearerr CI gate, or parse a one-line JSON error envelope from stderr.
---

# Clearerr

Turn every failure site into a typed envelope carrying a stable `code`, `context`, `fix.hint`, and `cause`, then enforce it with the linter and emit one-line JSON for agents.

## When to Use This Skill

- The user asks to adopt Clearerr, add structured errors, or replace bare `throw new Error(...)`.
- The user mentions `clearerr.codes.json`, `.clearerrrc.json`, `err({...})`, or `installAgentHandler`.
- The user asks to scan/lint throw sites, measure structured-error coverage, or add a CI error gate.
- The user asks to register, list, or validate error codes.
- You need to diagnose a failed command from a Clearerr JSON envelope on stderr.

## Core Workflow

1. **Verify prerequisites.** Node 20+, an ESM project (`"type": "module"` or `.mjs`), and a `tsconfig.json`. Run every command from the project root.
2. **Scaffold.** `npx clearerr init` (or `pnpm exec clearerr init`) writes `.clearerrrc.json` and `clearerr.codes.json`. It skips existing files; use `--force` only when overwriting is intended.
3. **Register codes before use.** Add each new literal code to `clearerr.codes.json` in the same change. Keys must match `^[A-Z][A-Z0-9_]*$` and are case-sensitive. Allowed metadata: `description`, `severity`, `retryable`, `docs`.
4. **Convert one failure mode at a time.** Replace the throw with:
   ```ts
   throw err({
     code: 'CONFIG_INVALID_PORT',
     message: 'Invalid port 99999',
     context: { port: 99999, expected: '1-65535' },
     fix: { hint: 'Set PORT to 1-65535', retryable: 'no' },
     severity: 'fatal',
     phase: 'validate',
   })
   ```
   `context` must be non-empty. In a `catch`, forward the original error as the **second argument**: `err(spec, { cause: error })`.
5. **Mark boundaries.** Add edge-file globs (HTTP handlers, jobs, CLI entry points, startup) to `boundaries` in `.clearerrrc.json`; `require-fix-hint` applies only there.
6. **Install the runtime handler once**, at process entry before application code:
   ```ts
   import { installAgentHandler } from 'clearerr'
   
   installAgentHandler()
   ```
   Uncaught `ClearerrError` instances become one JSON line on stderr and exit `1`.
7. **Scan and baseline.** `npx clearerr scan ./src`; use `--format json` for machine output. `scan` is read-only and exits `0` on findings unless a gate flag is present.
8. **Gate CI gradually.** `npx clearerr scan --ci` fails on findings at `failOn` (default `error`). Add `coverageThreshold` to `.clearerrrc.json` or pass `--coverage 0.8` to enforce coverage, then ratchet upward.

## Consuming an Envelope

- Find the **last** JSON line on stderr and parse it when `schemaVersion === 1` and `code` is a string.
- Act on `code`, `context`, `fix.hint`, and `cause`; use `fix.retryable` (`no` / `once` / `backoff`) to decide whether to retry. Missing `fix` means treat as `no`.
- Do not re-read source unless the envelope lacks a fact you need.
- A scan report is **not** an envelope: it is one object on stdout with `tool`, `findings`, and `coverage`.

## Critical Gotchas

- **Cause is positional.** `cause` is not a spec field. Use `err(spec, { cause: error })`; otherwise `preserve-cause` fires inside `catch`.
- **Unregistered codes are errors.** With a registry present, `stable-codes` rejects any literal code not in `clearerr.codes.json`; a dynamic code is only a warning. Renaming or removing a code is a breaking change.
- **`--ci` does not enforce coverage by itself.** Set `coverageThreshold` or pass `--coverage`. Also, `--ci` has no baseline: it fails on every existing finding, so set `failOn` to match the current state before enabling it. An explicit `--fail-on` overrides `--ci`.
- **Scan scope comes from tsconfig.** Only files included by `tsconfig` (and inside the scan target) are seen; JavaScript needs `allowJs`, and tests count if included. A missing tsconfig fails the run.
- **`installAgentHandler` catches `uncaughtException` only.** Add a `process.on('unhandledRejection', ...)` listener if rejected promises must emit envelopes.
- **Config strictness differs.** The CLI rejects unknown keys and wrong types; the runtime reads only `redact` and ignores typos. Validate with `clearerr scan` before relying on redaction. Redaction matches exact, case-sensitive **keys**, not values, and reads `.clearerrrc.json` from `process.cwd()`.
- **Do not assume output shape.** `formatForAgent` can return `{}` when the envelope exceeds `maxBytes`; consumers must handle missing `schemaVersion`/`code`. Envelopes belong on stderr, not mixed into stdout.
- **Node/ESM only.** The runtime is not browser-safe; never install the handler in browser code. Use `import`, not `require`.
- **Unpublished package.** If `npx clearerr` cannot resolve, build the checkout and run `node bin/clearerr.mjs <command>`.

