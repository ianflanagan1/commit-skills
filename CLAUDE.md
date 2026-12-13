## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`. No Claude Code hook checks this project: static-checks leaves alone a project with a `pre-commit` task.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check` | Nothing: the scripts are formatted by hand |
| `lint` | Nothing: there are no project rules yet |
| `analyze` | ShellCheck on every `.sh` file in `shared/`, `skills/` and `tests/` |
| `test:unit` | The fast shunit2 tests, `reference_test.sh`, `check-commit_test.sh` and `staged-context_test.sh`, which the hook can run; or just the test files given after `--` |
| `test:all` (alias `test`) | Every shunit2 test, the slow ones in `SLOW_TESTS` among them (over two minutes together), or just the test files given after `--` |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |

The hook doesn't run the slow tests, so run `devbox run -- task check` before committing a change to `shared/scripts/amend-context.sh`, `branch-base.sh`, `branch-context.sh`, `history-versions.sh`, `rewrite.sh`, `stage-lines.sh` or `uncommitted-context.sh`, to `tests/helpers.sh`, or to the structure of `skills/` (`skills_test.sh`: the shared files each skill inlines and links, `shared/` among them).

Parallel agent sessions each work in a slot of the agent worktree pool (`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by `.agent-worktrees.toml`. A slot is at `~/agent-worktrees/claude/commit-skills/slot-NN`, so a path to anything outside the repository must not be relative.

@~/projects/agent-worktrees/AGENT.md
