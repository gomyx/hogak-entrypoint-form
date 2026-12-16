# hogak-entrypoint-form

hogak-entrypoint-form: point it at your Dockerfiles, get a list of entrypoint form findings, nothing more.

hogak-entrypoint-form - entrypoint form for Dockerfiles, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about entrypoint form
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/hogak-entrypoint-form/releases) and [wiki](https://github.com/gomyx/hogak-entrypoint-form/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/hogak-entrypoint-form
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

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

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context.

## Sample output

```
hogak-entrypoint-form [pass] instruction #1: build arguments declared before FROM are only visible to FRO
hogak-entrypoint-form [repair] instruction #2: ADD auto-extracts local tar archives while COPY does not
hogak-entrypoint-form [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
hogak-entrypoint-form [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
hogak-entrypoint-form [note] instruction #5: the latest tag is mutable and breaks reproducible builds
hogak-entrypoint-form [note] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
