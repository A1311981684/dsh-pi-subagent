# Changelog

All notable changes to this project are documented here. The format follows a
simple version-per-release list; this project is pre-1.0 and versioned by
capability, not by compatibility guarantees.

## 0.3.0

- Support DSH 0.4.0-rc.1 and later 0.4.x releases. Child sessions are now created
  through the `sessionData` service: `sessionData.create` →
  `sessions.prepare(data, { mode: 'create' })` → `data.flush()` → `enter` →
  `announce`.
- Remove the direct `sessionPersistence` dependency and write-handle ownership.
  Failed or cancelled openings and plugin unload now detach and close the
  caller-owned writable data; a retained session stays open across turns and is
  closed when the plugin unloads.
- Update the test fakes to the DSH 0.4 session lifecycle and add coverage for
  failure cleanup, cancellation before retention, unload, and backfill cleanup
  (65 tests).
- DSH 0.2.x and 0.3.x are no longer supported.

## 0.2.5

- Add `labelPrefix` (default `'pi · '`): every newly projected child session's
  label is prefixed so Pi rows stand out from Codex/Claude Code rows in DSH's
  subagent panel. Set it to `''` to disable the prefix. Existing catalog rows
  and rows written by `pi_recover_legacy` keep their old labels.

## 0.2.4

- Add the project icon (`icon.svg`), displayed in the plugin manager and on the
  plugin-market listing.

## 0.2.3

- First npm publication. `dsh plugin --profile web add dsh-pi-subagent` is now
  the primary install path; Git and local-checkout installs remain supported.

## 0.2.2

- Add an opt-in `pi_recover_legacy` maintenance tool (`recoverLegacy: true`).
  It scans the parent session for legacy `external` delegations, recovers each
  final answer from the stored run log, creates a real read-only child session,
  and appends a `（回填 …）` catalog row. `ids` repairs specifically listed
  incomplete sessions; the tool is idempotent and supports `dryRun`.

## 0.2.1

- Renamed the package and repository to `dsh-pi-subagent` (the previous
  `dsh-subagent-pi` name on npm belongs to an unrelated project). Behavior is
  unchanged; install the Git or local path instead of an npm name until a
  release under the new name exists.

## 0.2.0

Session-backed delegations.

- Every delegation now creates a real DSH child session: a one-shot catalog row
  in the parent, a `subagent/descriptor` v3, and a read-only transcript the
  official Subagent UI can open.
- Pi's `--mode json` event stream is projected live while the run is active:
  reasoning, visible text, tool calls with their arguments, tool results with
  error state, per-step token usage, and a real `turn/end`. Timestamps are the
  real run times, so the UI reports a true duration.
- One Pi turn maps to one DSH step, so multi-call runs read as a single turn
  with several steps.
- Delegation can be continued: pass the returned `session` id to reuse the same
  DSH child session and the same stored Pi conversation. Reuse appends a new
  turn; it does not add another descriptor or catalog row. Continuation works
  within one DSH host process.
- `logMode: "summary"` (default) writes a few-KB log per run instead of teeing
  the whole JSON stream; `logMode: "full"` keeps the previous behavior.
- `scripts/cleanup.mjs` prunes old logs by age (with `--dry-run` and a
  report-only `--sessions` mode for stored sessions).
- `bin/pi-dev` gained `--mode`, `--session-id`, and `--session-dir`.
- Read-only limitations are documented: one-shot children have no in-UI Stop,
  and cold sessions cannot be continued after a host restart.

## 0.1.0

Initial release.

- Pi exposed as an out-of-process DSH subagent backend through `pi-dev`.
- Bundled portable `bin/pi-dev` wrapper with a throwaway Pi state directory,
  credential handoff, fixed rules, a pinned model, and a delegation record.
- Bundle manifest, locale metadata, unit tests, and CI.
