# Working in T3 Fleet

T3 Fleet keeps every T3 Code environment equivalent. It is a companion to T3
Code, written so its packages could move into T3's monorepo: same stack
(TypeScript 7, Effect 4 rc.115, Node 24, pnpm 11, vite-plus), same
conventions, and the Effect language service's rules are errors here too.

- `packages/core` is the engine; `apps/cli` is the `t3-fleet` command.
- `packages/core/src/vendor/t3/` is copied from T3 Code at a pinned commit.
  Never edit it; refresh it with `scripts/vendor-t3.sh`.
- Probes are read-only. Anything that changes a machine is a fix, shown before
  it runs.
- Use T3's own interfaces (its CLI, its HTTP descriptor) instead of reading or
  writing its files, wherever T3 offers one.

A pull request merges only once Codex has reviewed its head commit and every
review thread is resolved (the `codex-review` status, from
`scripts/codex-review-status.sh`). Codex reviews new commits on its own; if
the status says it has not started, comment `@codex review`.

Checks: `pnpm typecheck`, `pnpm test`. Try it against real machines with
`pnpm --filter t3-fleet build && node apps/cli/dist/bin.mjs status`.

## The developer's machines are a live fleet

- `fix`, `sync`, `setup`, `leave`, `invite`, `approve`, `reject`, `t3 update`, `secrets`, `skills`/`mcp add`,
  applying anything in `ui` and `fleet_apply_fixes` change real machines or the shared fleet config and need the
  owner's go-ahead. `status`, `doctor` and `fix --dry-run` are read-only, but `status --changes` moves the baseline
  that scheduled checks compare against, so use plain `status`.
- A T3 update restarts that machine's T3 server and stops every thread on it, possibly yours.
- The developer's `t3-fleet` command can be this checkout's `apps/cli/dist`, so a build replaces it, and a fix
  run from it installs that bundle on every machine. Deploy only when asked, from a clean commit.
- A commit on the fleet config repo's `main` reaches every machine within seconds.
- Your shell may carry `T3_FLEET_CHECKOUT` and `T3_FLEET_SYNC_LOCK` from a real sync: run tests with
  `env -u T3_FLEET_SYNC_LOCK`.
- Secrets and tokens here are real. Never print, log or commit a decrypted value. This repo is public, so tests
  and examples use made-up hosts and data.
- Renaming the repo, npm package or Homebrew formula changes what users install: ask first.
