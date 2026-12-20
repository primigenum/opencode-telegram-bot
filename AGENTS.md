# AGENTS.md

> **DEPRECATED:** Superseded by the native OpenCode Android app (`../opencode-android`); new features are frozen. Keep only critical maintenance if the user explicitly asks. The deploy service may stay running until migration.

Instructions for AI agents working on **opencode-telegram-bot**, a Telegram bot that acts as a mobile client for OpenCode: it lets a user run and monitor coding tasks on a local machine through Telegram. Functional requirements and status: [PRODUCT.md](./PRODUCT.md).

## Stack

TypeScript 5.x strict, Bun >= 1.4.0 (runtime and package manager), `bun test` (vitest API shimmed through the `#vitest` subpath alias in `package.json` `imports` → `tests/helpers/vitest-shim.ts`), env vars (`.env`), custom logger with levels. Deps: `grammy`, `@grammyjs/menu`, `@opencode-ai/sdk`, `dotenv`, `bun:sqlite`. Tests: `bun:test` (`describe`, `test`, `expect`, `mock`, `spyOn`, `setSystemTime`, `jest`) + a vitest-compatible `vi` from the shim so files keep `import { vi } from "vitest"`. Lint/format: ESLint + Prettier via `bunx` (no node). Gate: `bun run check` = lint + build + tests.

## Architecture

Layers: Telegram bot (grammY middleware, commands, callbacks) → managers (session/project/settings/question/permission/model/agent/variant/keyboard/pinned) + OpenCode client (SDK + SSE subscription) → OpenCode server. Back: SSE events → listener → summary aggregator/tool managers → Telegram. Persistent state in `settings.json`; runtime state in in-memory managers; session/project/model/agent context synced through the API. The app is single-user by design.

## Agent rules

- Reply in the user's language. Use the `question` tool for plan confirmation; never make major decisions (architecture, mass deletion, risky changes) without explicit confirmation.
- Keep it minimal and surgical: no speculative features, abstractions or configurability; don't refactor or "improve" adjacent code; every changed line traces to the request; match existing style. For multi-step work, state a brief plan with a verification per step.
- Never create commits automatically; commit only when the user explicitly asks.
- If the runtime is Windows/PowerShell: avoid fragile one-liners and use absolute paths with file tools.

## Bun-native APIs (no `node:*` imports in `src/`)

The source never imports `node:fs`, `node:fs/promises`, `node:child_process`, `node:util`, `node:url`, `node:os`, `node:http`, `node:https`, `node:crypto` or `node:readline`; use the Bun-native equivalents: `Bun.file(path)`/`Bun.write(path, data)`/`Bun.file(path).delete()` instead of fs read/write/unlink, `Bun.Glob` instead of `fs.readdir`, `Bun.file(path).stat()` instead of `fs.stat`, `.text()/.json()/.arrayBuffer()` instead of `fs.readFile(path, "utf-8")`, `Bun.spawn([...])`/`Bun.spawnSync([...])` instead of `child_process.spawn`/`exec`/`promisify(exec)` (`Bun.spawn(["mkdir", "-p", path])` for recursive dirs), `Bun.CryptoHasher` instead of `crypto.createHash`, global `crypto.randomUUID()`, `Bun.inspect` instead of `util.inspect`, global `fetch` (+ `proxy` option) instead of `node:http`/`node:https` + `https-proxy-agent`/`socks-proxy-agent`, `Bun.fileURLToPath` instead of `fileURLToPath`, `bun:path` instead of `node:path`, `process.env.HOME`/`USERPROFILE` instead of `os.homedir`, and `for await (const line of console)` or `Bun.stdin.stream()` instead of `readline`/`readline/promises`.

## Code style and errors

Code, identifiers, comments and in-code docs in English; user-facing Telegram messages localized through i18n. Prefer `const` over `let`, clear names, small focused functions, `async/await` over `.then()`. Wrap async operations in `try/catch`, log errors with context (session ID, operation), send understandable messages to users and never expose stack traces.

## Bot commands

The command list lives only in `src/bot/commands/definitions.ts` (`status`, `new`, `abort`, `sessions`, `projects`, `rename`, `opencode_start`, `opencode_stop`, `help`, each with an i18n description key). When adding a command, update `definitions.ts` only: the same source feeds Telegram `setMyCommands` and help/docs. Never duplicate the list elsewhere.

## Logging

Use `src/utils/logger.ts` (levels `debug`/`info`/`warn`/`error`, default `info`), never raw `console.log`/`console.error` in feature code. Source mode writes `<project root>/logs/bot-YYYY-MM-DD_HH-MM-SS_<pid>.log` (gitignored: search it with `path: "logs"`, `pattern: "*.log"`); installed mode writes daily `logs/bot-YYYY-MM-DD.log` under the app home. Internal diagnostics go to `debug`, important operational events to `info`.

## Testing

- Unit-test business logic, formatters, managers and runtime helpers; integration-style tests mock the OpenCode SDK. Focus on critical paths, use descriptive names and Arrange-Act-Assert, `vi.mock()` for external deps (routes to `bun:test` `mock.module()`).
- `bun test` discovers `tests/**/*.test.ts`; `bunfig.toml` loads `tests/setup-preload.ts` and `tests/setup.ts` (env defaults + singleton reset). Files import from `"#vitest"` (subpath alias), avoiding bun's limited built-in vitest namespace.
- `vi.useFakeTimers()` + `vi.setSystemTime(...)` work; `vi.advanceTimersByTime` delegates to `bun:test.jest.advanceTimersByTime` (bun >= 1.4.0 advances accumulatively), and `vi.waitFor` advances the fake clock itself when fake timers are active.
- Known bun 1.4.0 bug: an `expect(promise).rejects/.resolves` registered while fake timers are active hangs when the promise settles from a fake timer; create the assertion after advancing the clock (see `tests/app/services/edge-tts.test.ts`) or use `accelerateTime()` (manual clock, see `tests/utils/telegram-rate-limit-retry.test.ts`).
- Bun limitations: `vi.mock(path, factory)` only intercepts dynamic imports (static imports are evaluated first), so this fork avoids `node:*` in the source and tests mock with `vi.stubGlobal("Bun", …)` or `await import()`; `vi.resetModules()` is a no-op (no public module cache reset), the portable fix is a factory function that returns fresh state.

## STT / voice pipeline (fork addition)

Voice notes: Telegram OGG/OPUS → download → `ffmpeg` to 16 kHz mono WAV → `POST {STT_API_URL}/audio/transcriptions` → text in chat + to OpenCode. Local ASR: container `llama-asr` (:8080, llama.cpp Vulkan, Qwen3-ASR-1.7B Q8_0 + mmproj), configured by the systemd drop-in `~/.config/systemd/user/opencode-telegram-bot.service.d/stt-local.conf`. Optional domain glossary `STT_DOMAIN_FILE`: JSON with `hotwords` (sent as the transcription `prompt`) and `corrections` (post-ASR, case-insensitive, word-boundary, accent-tolerant, longest keys first), reloaded per transcription; live file `~/.config/opencode-telegram-bot/stt-domain.json`. Hotwords clearly raise key-term accuracy; whisper large-v3-turbo (legacy `whisper-server.service` :21000) was rejected (it translates code-switched speech and hallucinates). Deploy: the systemd service runs from `/home/ovreuc/opencode-telegram-bot-deploy` (a separate checkout pinned to a commit, NOT this dev tree); update with `git fetch origin && git checkout <sha>` + `systemctl --user restart opencode-telegram-bot.service`.

## Local PDF extraction (fork addition)

When the active model doesn't support PDF input (`input.pdf === false`), the bot extracts PDFs locally with poppler-utils instead of requiring `DOC_EXTRACTOR_URL`: digital PDFs via `pdftotext` (stdin, 100k chars cap); scanned ones render the first 5 pages with `pdftoppm` to JPEG when the model accepts images, else `bot.document_extraction_error`. `DOC_EXTRACTOR_URL` stays as fallback for hosts without poppler and for non-PDF office formats; local extraction wins when available. Service: `src/app/services/local-pdf-extractor-service.ts` (available when `pdftotext` is on PATH; no new deps).

## Session title fallback (fork addition)

OpenCode titles a new session `New session - <ISO timestamp>` and replaces it once after the first message; if that call fails the error is swallowed and never retried. The bot renames only sessions it created itself: when one goes idle with the placeholder title, it sets it from the first user prompt via `session.update`. Helpers: `src/app/utils/session-title.ts`, `src/app/services/session-title-fallback-service.ts`, hooks in `prompt.ts`, `new-command.ts`, `command-catalog-callback-handler.ts` and `event-subscription-service.ts`. Sessions with a real title, pre-existing ones and child sessions are never touched. `scripts/backfill-session-titles.ts` (dry-run by default) covers sessions from before a restart.

## CJK guard + auto-correction (fork addition)

The primary fix is in opencode itself (global plugin `~/.config/opencode/plugins/cjk-guard.ts`, hook `experimental.text.complete`): it replaces mostly-CJK completed text with a Spanish notice before persisting and asks the model to rewrite at `session.idle`, so every client gets the clean version. The bot is the delivery layer and fallback (dormant when the plugin already replaced the text): (1) every outgoing message passes `src/bot/render/cjk-guard.ts`; CJK is stripped at the render/construction layers and the `telegram-text.ts` send/edit/draft helpers rebuild any part still carrying CJK from its sanitized plain projection (clean messages untouched, returned by reference); (2) when a completed assistant message is mostly CJK, `cjk-correction-service` (hooked in the `event-subscription-service` completion callback) asks the same session to rewrite it in Spanish, max 2 attempts per streak, reset by any clean message, with the prompt registered as suppressed input (no notification). The broken message shows `cjk_guard.correcting_notice`; exhausted attempts or failure → `cjk_guard.blocked_notice`; TTS is skipped for replaced messages. Detection logs at WARN with `[CjkGuard]`.

## OpenCode SDK

`import { createOpencodeClient } from "@opencode-ai/sdk"` → `const client = createOpencodeClient({ baseUrl })`; then `client.global.health()`, `client.project.list()/current()`, `client.session.list()/create({ body })/prompt({ path, body })/abort({ path })` and `client.event.subscribe()` (`for await` over `events.stream` for SSE). Docs: https://opencode.ai/docs/sdk.

## Workflow

Read [PRODUCT.md](./PRODUCT.md) for scope/status, inspect the code before changing it, align major architecture changes (including new deps) with the user, add or update tests, run `bun run check`, update PRODUCT.md checkboxes when relevant, and keep the code clean and consistent.
