# Runtime Environment

- Node.js 24 is installed through NVM at `~/.nvm/versions/node/v24.19.0`.
- Do not treat the system Node.js 18 installation as authoritative.
- For Node-based commands, source `~/.nvm/nvm.sh` or prepend `~/.nvm/versions/node/v24.19.0/bin` to `PATH`.

## Subagent Session Hygiene
- Child (subagent) sessions are reaped by age: `opencode-session-reap --days 7` lists them, and `--execute` deletes them. It only touches sessions that have a parent_id and skips anything the server reports as active.
- Never delete the current session, and never hand-delete a session without a parent_id.

## Observer spawns (Ember vision)
- The observer default is Muse Ember 1.1 `#medium` (see the `agents` map in `opencode.jsonc`). Ember reads images well but PDFs render blank through the read tool: before spawning an observer on any PDF, convert the relevant pages to PNGs first — `pdftoppm -png -r 300 <file.pdf> /tmp/opencode/<name>/page` (use `-f`/`-l` for page ranges in large PDFs) — and pass the PNG paths. Verified 2026-12-15 (birth-certificate spike: blank as PDF, full extraction as PNG).
- DeepSeek V4.1 Flash is oracle-only (`#high`); do not use it for observer work — it did not return within 7+ min at `#max` or 10+ min at `#high` on a four-file spike.
