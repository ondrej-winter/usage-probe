# usage-probe

A Python application structured with hexagonal (ports-and-adapters) architecture.

## Setup

Requires [uv](https://docs.astral.sh/uv/) and Python 3.13+.

Install all dependencies (including dev tools):

```bash
uv sync --all-extras
```

## Quality gate

Run in this order before any handoff or PR:

```bash
uv run ruff check . --fix   # auto-fix lint and import issues
uv run ruff format .         # format code
uv run ruff check .          # lint (no auto-fixes)
uv run mypy .                # type check
uv run pytest                # run tests
```

## Architecture overview

The project follows hexagonal architecture with inward-pointing dependencies:

```
src/usage_probe/
├── domain/          # Pure business logic — no I/O, no framework imports
├── application/     # Use cases and orchestration
│   └── ports/       # Port interfaces (ABCs / Protocols) for input and output
└── adapters/
    ├── input/       # Driving adapters (CLI, HTTP, …)
    └── output/      # Driven adapters (persistence, external APIs, …)
```

### Dependency rules

| Layer | May depend on |
|---|---|
| `domain/` | `domain/` only |
| `application/` | `domain/` |
| `adapters/input/` | `application/` ports |
| `adapters/output/` | `application/` ports |

Adapters must never import each other directly; interaction goes through application ports.