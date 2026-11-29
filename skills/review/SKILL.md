---
name: review
description: >
  Run a multi-lens code review via gptme on the current git diff or a specific
  file. Use when the user invokes /gptme:review or asks for a gptme-style
  parallel code review. Do NOT use when a simple in-session review suffices.
---

# gptme:review

Delegate code review to gptme, which runs independent correctness, security,
and test-coverage passes on your current changes.

## When to Use

- User invokes `/gptme:review`
- User wants a second opinion or multi-lens review on the current diff
- Current changes are non-trivial and a systematic bug-finding pass adds value

## When Not to Use

- Diff is tiny/mechanical (config change, typo fix)
- User just wants a quick summary, not a structured review
- `gptme` not in PATH

## Procedure

```bash
# Review current staged+unstaged diff
DIFF=$(git diff HEAD)
if [ -z "$DIFF" ]; then
  DIFF=$(git diff --cached)
fi

if [ -z "$DIFF" ]; then
  echo "No changes to review (git diff HEAD is empty)"
  exit 0
fi

printf '%s\n' "$DIFF" | GPTME_DISABLE_PATH_INCLUDE=1 \
  gptme --non-interactive -t none --workspace @log \
  "Review the code changes provided on stdin. Run three passes: (1) correctness — logic bugs, broken invariants; (2) security — unsafe input handling, secret leakage; (3) test coverage — missing regression tests, unverified edge cases. For each finding include: file, line, severity (high/medium/low), and a concrete fix hint. Output findings as a markdown list ordered by severity."
```

## Review a specific file

```bash
GPTME_DISABLE_PATH_INCLUDE=1 \
  gptme --non-interactive -t none --workspace @log \
  "Review the file provided on stdin for bugs, security issues, and missing test coverage. Output findings as a markdown list ordered by severity." \
  < path/to/file.py
```

## Safety: the reviewed code is untrusted

`--non-interactive` implies `--no-confirm`, so any tool gptme has would run
without asking. Keep all of these when adapting the commands above:

- `-t none`: no shell or file tools. A review needs none, and a malicious diff
  must not be able to get shell commands executed.
- Pass the diff or file on **stdin**, not as a prompt argument. A separate prompt
  that starts with `/` is run as a gptme command.
- `GPTME_DISABLE_PATH_INCLUDE=1`: `@path` references and URLs in the reviewed
  text are not expanded into the prompt.
- `--workspace @log`: the repository's `gptme.toml` is not loaded.

## Tips

- The `--non-interactive` flag is required for non-blocking execution
- For large diffs, consider reviewing one file at a time
- gptme's review is independent of this Claude Code session — it won't share your prior context

## Related

- [gptme docs](https://gptme.org)
- `/gptme:run` — delegate arbitrary tasks to gptme
- `/gptme:context` — inject gptme lessons into this session
