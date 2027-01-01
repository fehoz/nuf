# Using nuf

This usage guide shows how to run nuf on email addresses and headers, from a one-off spam measure check to a step in a CI job.

```sh
python -m nuf sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
