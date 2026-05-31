# Miriada

Open-source Python libraries from a small team that's been shipping production code for over a decade.

## About

Miriada is an independent software studio. Over 10+ years of client and in-house work we built up our own toolbox — small, focused Python libraries that remove friction from everyday backend work.

We're gradually open-sourcing pieces of that toolbox. The goal is to put simple, well-scoped utilities into the world. If they're useful to you, great. If you spot something broken or missing, issues and pull requests are welcome.

All libraries are released under the MIT license.

## Projects

Each library does one thing and tries to do it well.

- **[initially](https://github.com/miriada-io/initially)** — bootstrapping utilities for Python services: parse `argv` and a config file (`.toml`/`.ini`) straight into a dataclass, set up root logging.
- **[asynchronously](https://github.com/miriada-io/asynchronously)** — asyncio building blocks for service lifecycle, retries, periodic jobs, and structured concurrent awaiting.
- **[typeful](https://github.com/miriada-io/typeful)** — runtime type introspection, validation, and casting — including dict-to-dataclass conversion with nested fields, unions, and per-field errors.
- **[wireform](https://github.com/miriada-io/wireform)** — a `json.dumps` drop-in that serializes dataclasses, `datetime`, `Decimal`, `bytes`, sets, and exceptions without custom encoders.
- **[iffy](https://github.com/miriada-io/iffy)** — small utilities for conditional `dict`, `list`, and `set` operations — skip `None`, merge nested dicts, pick keys, collect or raise exceptions.
- **[runstamp](https://github.com/miriada-io/runstamp)** — build a process/service runtime stamp from a `str.format` template and a handful of pluggable value sources.
- **[no-value](https://github.com/miriada-io/no-value)** — a sentinel value for "not provided", so you can distinguish it from `None` in update APIs and partial payloads.
- **[exceptly](https://github.com/miriada-io/exceptly)** — tiny utilities for raising exceptions on a condition and rendering them as readable strings.

More to come as we clean up and document the rest.
