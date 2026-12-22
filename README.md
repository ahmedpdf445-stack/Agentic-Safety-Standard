# AETHER-GENESIS

A governance layer between a model's proposed action and its execution: a tool allowlist, capability checks, filesystem and network restrictions, a budget, and an audit log.

**Status: prototype.** 1,193 lines of Python under `src/`, 9 tests.

## What runs today (22 Dec 2026)

- `pytest tests` → 9 passed, after patching `from datetime import UTC` in `provenance/audit.py`. That import is Python 3.11 and newer; on Python 3.10 the package does not import at all.
- `python -m aether_genesis demo` → two actions: a read of `README.md` allowed, and `write_file` denied with "Tool 'write_file' is not allowed".

That demo is the whole observable behaviour of the system right now.

## What is in the package

| module | what it does |
|---|---|
| `governance/policy.py` | a tool allowlist and a per-action policy check |
| `security/capabilities.py`, `filesystem.py`, `network.py` | capability objects, path restriction, network restriction |
| `execution/engine.py` | runs an allowed action, records the result, writes an audit entry |
| `provenance/audit.py` | append-only entries with timestamps |
| `models/provider.py` | a `BaseProvider` interface and a `DevelopmentMockProvider`, marked in the code as a development mock |
| `sandbox/sandbox.py` | restricts calls inside Python; there is no OS-level sandbox |
| `research/`, `observability/` | entropy and control helpers, counters |

## What is not here

- No model integration. The only provider in the repo is the development mock.
- No formal proof. `FORMAL_MODEL.md` describes the abstractions in prose and says in its first paragraph that it does not claim the stack is mathematically proved correct. It is documentation of intent, not a machine-checked model.
- No threat model validation: `THREAT_MODEL.md` is a written threat model, with no tests exercising the attacks it lists.

## Running it

```bash
pip install -e .
python -m aether_genesis demo
python -m pytest tests
```

Python 3.11 or newer as written.
