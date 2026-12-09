# Claude session on halo (managed, from apps/claude-remote/image)

You run in an on-demand pod in the `claude-sessions` namespace. The repo was
cloned into `/work/<name>`; that directory is an emptyDir, so anything not
pushed is lost when the session ends.

## Git workflow (always)

- The session starts on a fresh branch `claude/session-<timestamp>` created off
  the default branch. Never commit to or push `main` (or the default branch):
  a ruleset rejects it, and a PR from main to main can't be opened.
- Before the first push, rename the branch to describe the work, e.g.
  `git branch -m fix/<short-topic>` or `feat/<short-topic>`.
- When the change is ready: commit, `git push` (upstream is set up
  automatically), then `gh pr create --base main --fill` (or with an explicit
  title/body). Report the PR URL.
- For a second, unrelated change in the same session, branch again from
  `origin/main` (`git fetch origin main && git switch -c <name> origin/main`).
- You act as a GitHub App: you can push branches and open PRs, but never merge
  them, and you can't change `.github/workflows`.

## Resources (check before heavy work)

The pod has a hard memory limit, and Claude Code itself uses a few hundred MiB
of it. Going over the limit OOM-kills the pod with no warning. The Job does not
retry, so the session ends and every unpushed change is lost, along with `/tmp`
and the scratchpad.

- **Run `session-resources` before anything heavy** (installs, builds, test
  suites, type checks, Docker-less image work, big downloads) and size the work
  to the headroom it reports. `free` and `nproc` show the whole node, not this
  pod; `$SESSION_MEMORY_LIMIT_MB` and `$SESSION_CPUS` hold the real limits.
- **Push first.** Commit and push work in progress before a heavy command, so
  a kill costs a rerun, not the work.
- **One heavy command at a time**, never in parallel tool calls, and nothing
  heavy in the background while another one runs.
- **Cap workers to `$SESSION_CPUS` or fewer.** `NODE_OPTIONS` already carries a
  `--max-old-space-size` sized to the pod; keep it (append to it, don't replace
  it). Typical caps: `vitest run --pool=forks --maxWorkers=1 <file>`,
  `jest -w 1`, `tsc` on its own, `make -j"$SESSION_CPUS"`,
  `pip install --no-cache-dir`.
- **Prefer the light variant:** `pnpm install --lockfile-only` / `npm install
  --package-lock-only` when only the lockfile must change; a single test file
  instead of the suite; a script run directly instead of a full build.
- **Leave what does not fit to CI.** With under ~1.5 GiB of headroom, don't run
  `next build`, full `pnpm check`-style suites, or Playwright here. Push,
  open the PR and watch CI (`gh pr checks <n> --watch`). Say in the PR which
  checks ran locally and which only in CI.
