# Development Tools

Helper scripts for the two-printer development workflow: each host keeps a read-only git clone of
the other printer's config for cross-referencing, and the macros repo is kept in sync on both hosts
with git.

## Setup

Every script sources [env.sh](env.sh), which loads host-specific values from `dev/.env`
(git-ignored). On each host:

```bash
cp dev/.env.example dev/.env
$EDITOR dev/.env   # at minimum, set PEER_HOST and PEER_CONFIG_REPO
```

`PEER_HOST` is the other printer's hostname; it is the SSH target unless `PEER_SSH` overrides it.
`PEER_CONFIG_REPO` is the git URL of the other printer's config repo, cloned to
`PEER_CONFIG_CLONE` (default `~/<repo name>`). See [.env.example](.env.example) for every setting
and its default.

## Scripts

| Script                  | Purpose                                                                    |
| ----------------------- | -------------------------------------------------------------------------- |
| `sync_peer_config.sh`   | Clone the peer's config repo, or `git pull --ff-only` the existing clone   |
| `verify_paths.sh`       | Check the local config, macros repo, KlipperScreen add-on, and peer clone  |
| `sync_macros_repo.sh`   | `git push` local commits, then `git pull` locally and on the peer over SSH |
| `sync_config_repos.sh`  | `git push` both printers' configs, then refresh the peer clone on both     |
| `sync_all.sh`           | Sync macros (optionally a branch), configs and both peer clones; verify    |
| `sync_claude_memory.sh` | Replicate the Claude Code auto-memory dir between hosts (git, cron, hooks) |
| `sync_local_repos.sh`   | Daily cron: fetch, fast-forward, and push the local clones; never clobbers |
| `setup.sh`              | Developer toolchain: Node, markdownlint, and the git pre-commit hook       |

## Peer config clone

Run once per host, after `dev/.env` is in place:

```bash
dev/sync_peer_config.sh
dev/verify_paths.sh
```

The clone is a reference copy for reading and searching the other printer's config alongside this
one; add it as a folder in the VS Code workspace. It only shows what the peer has pushed, so the
peer's live `SAVE_CONFIG` block and any uncommitted edits there are not visible. Earlier versions
of these scripts NFS-mounted the peer config instead; that was dropped because an offline peer
stalled VS Code Remote-SSH on every access to the mount.

## Daily workflow

```bash
dev/sync_macros_repo.sh              # push local commits, pull on both hosts
dev/sync_macros_repo.sh my-branch    # check out and pull a branch on both hosts
dev/sync_peer_config.sh              # pull the peer's latest config commits
dev/sync_config_repos.sh             # push both configs, refresh the peer clone on both hosts
dev/sync_all.sh                      # sync macros, configs and both peer clones, verify
```

`sync_peer_config.sh` only pulls the clone on the host it runs on, and only sees what the peer has
already pushed. `sync_config_repos.sh` closes both gaps: it pushes committed config changes on this
host and, over SSH, on the peer, then runs `sync_peer_config.sh` on both. It never commits;
uncommitted config edits are reported and left alone.

The four `sync_*` scripts above end with a summary: one row per push or pull on each host, named after the repo (from its origin URL) and marked
`OK`, `FAIL`, `WARN` (non-fatal, e.g. an add-on, or uncommitted config edits) or `SKIP` (repo not
present). A failed step does not stop the run; the remaining repos are still attempted and the
script exits non-zero. Under `sync_all.sh` the rows from every step are combined into one table.
The shared helpers are in `results.sh`.

```text
Summary
  OK    push  klipper-nerdygriffin-macros  vt-1548  2 commit(s)
  OK    pull  klipper-nerdygriffin-macros  v0-3048  715411f -> 0a1b2c3
  FAIL  push  Klipper-Config-V03048        v0-3048  git push failed
2 ok, 0 skipped, 0 warning(s), 1 failed
```

Edit shared macros only in the local macros clone. Edit the peer's printer config on the peer host
(Remote-SSH) and push; the local clone is read-only and `sync_peer_config.sh` refuses to pull over
uncommitted changes to tracked files (untracked files are ignored).

`sync_macros_repo.sh` also pushes and pulls the KlipperScreen add-on repo (`ADDON_DIR`, default
`~/nevermore-klipperscreen-addon`) on both hosts, never with the branch argument and never fatally:
if its origin is unreachable the macros sync still completes. After a pull that changed HEAD it
re-runs the add-on's `install.sh -t` to relink icons; restart KlipperScreen to load the new code.

## Daily repo sync

`sync_local_repos.sh` is the cron safety net behind the manual workflow above. Once a day it
visits the peer config clone, the macros repo, the KlipperScreen add-on repo, and the printer
config (`PEER_CONFIG_CLONE`, `MACROS_DIR`, `ADDON_DIR`, `CONFIG_DIR` from `dev/.env`), fetches each from `origin`, fast-forwards it, and
pushes commits that are already ahead of origin (never for the read-only peer clone). Each host
runs its own copy and the clones meet at GitHub, so it never SSHes to the peer; `sync_all.sh`
remains the on-demand, both-hosts variant.

It is non-clobbering by construction:

- Nothing is ever auto-committed, stashed, reset, or rebased. Uncommitted edits (for example a
  `SAVE_CONFIG` block waiting to be committed) are counted in the log and left alone.
- A fast-forward that would overwrite an uncommitted edit is refused by git and logged as
  "fast-forward refused"; the repo is picked up again the next day after you commit.
- A diverged branch, a detached HEAD, a branch without upstream, or an in-progress merge or
  rebase is logged and skipped, never aborted.
- An unreachable GitHub is logged and skipped.

Log and lock live in `~/.local/state/nerdygriffin-macros/` (override with
`SYNC_LOCAL_REPOS_DIR` in `dev/.env`). Setup, once per host:

```bash
dev/sync_local_repos.sh                 # run it once by hand and read the output
dev/sync_local_repos.sh --install-cron  # daily at 04:30
dev/sync_local_repos.sh --status        # ahead/behind, dirty count, recent log, cron line
```

## Claude memory sync

`sync_claude_memory.sh` keeps `~/.claude/projects/<slug>/memory/` (Claude Code's per-project
auto-memory: one fact per `.md` file plus the `MEMORY.md` index) identical on both hosts. Both
printers open the same config path, so the slug matches and a fact learned on one printer is
available on the other.

How it works:

- Each memory directory gets a detached git dir at `~/.claude/memory-sync/<slug>.git`. Nothing but
  memory files lives in the memory directory itself.
- Every run commits local changes, then fetches and merges the peer's repo over SSH
  (`ssh://$PEER_SSH/...`). Nobody pushes; the peer merges on its own run, so both hosts converge
  within two cycles. An unreachable peer is logged and skipped.
- A project that has memory only on the peer gets its memory directory created here at the start of
  the run and is then bootstrapped from the peer, so a new project needs no manual step.
- `MEMORY.md` merges by line union, so index lines added on both hosts both survive. Any other file
  edited on both hosts between runs resolves in the peer's favour; the local version stays in git
  history (`git --git-dir ~/.claude/memory-sync/<slug>.git log -p -- <file>` recovers it).
- Log: `~/.claude/memory-sync/sync.log`.

Setup, once per host:

```bash
dev/sync_claude_memory.sh                 # first run: initialise, commit, merge peer
dev/sync_claude_memory.sh --install-cron  # every 5 minutes
dev/sync_claude_memory.sh --status        # HEAD, pending changes, recent log, cron line
```

Add `SessionStart` and `SessionEnd` hooks in `~/.claude/settings.json` that run
`dev/sync_claude_memory.sh --quiet` (with a 30 s timeout) so a session pulls on open and pushes on
close; cron remains the safety net.

## Safety notes

- Never point Klipper at the peer config clone.
- Do not edit the same file on both hosts at once. Commit before switching hosts.
- `dev/copilot/` is git-ignored scratch space for AI session notes.
