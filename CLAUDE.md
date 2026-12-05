# CLAUDE.md

Rules for an agent that works in this repository. Each rule names the failure that it prevents.

## Gates

CI (`.github/workflows/ci.yml`) runs these commands. Run them in this order.

```bash
uv sync --locked
uv run pytest -q
```

- Run all gates before each commit and push. Do not merge while CI is red or running.
- `uv run pytest -q` takes about 5 minutes (20 tests, 293 s on 2026-12-05).
- CI runs no static check. `.claude/hooks/fast-gates.sh` reads `.brigade/config.yaml`, finds no `fast` command and runs nothing. Run the tests yourself.
- Change gate commands in `.brigade/config.yaml` only.

Reason: the record is clean, and these rules keep it clean. Measured with `gh api` on 2026-12-05: 0 failures in the last 35 workflow runs, and 0 of 8 merged PRs had a red or running check at merge.

## Numbers in documents

Each number in a doc, CHANGELOG or commit message must come from a file or a command run in the session. Put the file path or the command next to the number. Reason: commit 58bcb95 ("correct the family gains for multiplicity") corrected reported numbers.
