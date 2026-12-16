# Using hogak-entrypoint-form

This usage guide shows how to run hogak-entrypoint-form on Dockerfiles, from a one-off entrypoint form check to a step in a CI job.

```sh
python -m hogak-entrypoint-form sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
