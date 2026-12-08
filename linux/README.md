# Linux quick-capture & sync (Phases 5–6, hardening partial)

Unified `memos` CLI with local-first instant quick-capture, per-note mirror (`notes/*.md` + frontmatter/state), and bidirectional Memos API sync (create/read/list/edit/delete, conflicts/resolve, core metadata). Implements the core of PRD v0.2 Phases 5–6; Phase 7 hardening is in progress.

## Requirements

- Linux with `bash` 4.0+ (script uses Bash features such as associative arrays), `curl`, `jq`
- `libnotify` (`notify-send`) — optional
- `neovim` (`nvim`) — for `new`/`edit`
- `systemd --user` session

`curl` requests use default timeouts (`--connect-timeout 10 --max-time 30`), overridable via `MEMOS_CURL_CONNECT_TIMEOUT` / `MEMOS_CURL_MAX_TIME`.

## Install / update

```bash
make install   # or: ./scripts/install.sh install
make update
make status
```

Installs `~/.local/bin/{memos,memo-quick,memo-nvim}` and `~/.config/systemd/user/memo-sync.{service,timer}`.

## Configure

Edit `~/.config/memo-quick/env` (chmod 600):

```bash
MEMOS_URL=https://your-memos.vercel.app
MEMOS_TOKEN=<personal-access-token>
# Optional:
# MEMOS_VISIBILITY=PRIVATE|PROTECTED|PUBLIC
# MEMOS_API_PATH=                 # force API root (e.g. /api or /api/v1); auto-detected if unset
# MEMOS_NOTES_DIR=$HOME/notes/memos
# MEMOS_QUICK_MODE=local          # local (instant, default) | sync (wait for remote ID)
```

## Usage

```bash
memos                      # Neovim scratchpad → create new note
memos "hello world"        # quick-create (shorthand, instant local-first)
memos add [--sync] "hi"   # quick-create (--sync waits for remote ID)
echo "note" | memos add

memos pull                 # pull remote memos into local mirror
memos list [--asc]         # list local mirror, newest first (or --remote)
memos read <ref>           # show note (uid/name/prefix)
memos edit <ref>           # edit in $EDITOR and push update
memos rm <ref>             # delete note (alias: delete)
memos conflicts            # list sync conflicts
memos resolve <ref> --keep-local|--keep-remote  # resolve a conflict
memos push                 # push local changes (dirty notes + queue), no pull
memos sync                 # push local changes + pull
memos flush                # flush outbound queue only
memos completion zsh       # source <(memos completion zsh)

# Compatibility wrappers: memo-nvim, memo-quick
```

## Storage model (mirror)

- `~/notes/memos/notes/<uid>.md` — **one file per memo** with YAML frontmatter (`name`, `uid`, `visibility`, `state`, `pinned`, `tags`, `createTime`, `updateTime`) and content body.
- `~/notes/memos/.sync/state.json` — sync state/id mapping.
- `~/notes/memos/.queue.jsonl` — outbound operation queue (create/update/delete when offline or on failure).

**Recommendation/design (Phase 5/6):** per-note mirror files (stable ID mapping) are the canonical local representation for sync/edit. New captures create mirror files. Run `memos pull` to populate mirror from cloud (authoritative). Existing legacy daily logs `YYYY-MM-DD.md` (append-only, pre-mirror) are **not** auto-migrated/mapped to remote IDs (to avoid duplicates); keep them as archive/reference if present.

## Notes

- Quick-capture is local-first by default (`MEMOS_QUICK_MODE=local`): saves instantly, queues create, and triggers background flush (reconciled to remote ID on sync). Use `--sync` / `MEMOS_QUICK_MODE=sync` to wait for remote creation.
- `memos push` = detect/push dirty mirror notes + flush queued ops (no pull). `memos flush` = flush queued ops only. `memos sync` = push local changes + pull (bidirectional foundation).
- Delete propagation: `memos rm` deletes locally+remotely (or queues); `pull` removes locally if a previously-synced remote note is gone (keeps local and marks conflict if locally modified).
- Conflict handling: concurrent edits keep local and save remote as `*.remote-conflict-*`. Use `memos conflicts` / `memos resolve <ref> --keep-local|--keep-remote` (basic flow, no merge UI). Metadata sync (`visibility`, `state`, `pinned`, mirrored `tags`) is best-effort; attachments and incremental/cursor pull are still evolving (see PRD v0.2). Desktop/client integrations (Phases 3–4) are manual.
- API routes auto-detected (`/api` + `/memos` vs `/api/v1`); set `MEMOS_API_PATH` and/or `MEMOS_DEBUG=1` if needed.
