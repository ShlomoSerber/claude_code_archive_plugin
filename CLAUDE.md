# claude_code_archive_plugin

A cross-platform (macOS / Windows / Linux) Claude Code plugin that continuously archives every Claude Code session to Google Drive and treats the local disk as a cache of recent sessions. Full history stays searchable in natural language, restorable, and safe against disk loss.

## Read before changing anything

1. `docs/SPEC.md`: the product specification. It encodes what was agreed with the user, including the invariants and the reason behind each choice.
2. `docs/ARCHITECTURE.md`: the technical architecture and the code-quality standards.
3. `docs/STATUS.md`: what is done and what is open.

`src/` holds the implementation, laid out as `docs/ARCHITECTURE.md` describes. `dist/` holds the committed esbuild bundles; CI fails if they drift from `src/`.

## Rules

- The invariants in `docs/SPEC.md` ("Invariants" section) are non-negotiable. The most important: never delete a local session before its Drive copy is hash-verified, and a broken plugin must fill the disk rather than lose data.
- Choices in `docs/SPEC.md` and `docs/ARCHITECTURE.md` are settled. Do not change one silently; if one must change, raise it with the user and rewrite the affected section to the new state. Docs describe the current state only: no decision logs, changelogs or history notes.
- Target runtime is Node.js ≥ 22.16 with zero native npm dependencies. Do not add packages requiring node-gyp, prebuilt native binaries, or postinstall scripts.
- All code must work on macOS, native Windows, and Linux. No bash-isms in hook commands: hooks are one-liners of the form `node "${CLAUDE_PLUGIN_ROOT}/hooks/<name>.mjs"`; all logic lives in JS (`process.platform`, `node:path`).
- Locate Claude data via `CLAUDE_CONFIG_DIR`, falling back to `<home>/.claude`. Plugin state goes in the plugin data dir, never the plugin root.
- The Claude Code transcript JSONL format is internal and unstable: archive raw bytes verbatim; parse only for catalog extraction, failing soft.
