# KVD context

Umbrella repository for the [KVD](https://github.com/key-value-document/kvd-spec)
(Key-Value Document) ecosystem. It pulls every active KVD project together as a
Git submodule, so the specification, reference implementation, bindings, tools,
and language server can be inspected and developed from one checkout.

KVD is an opinionated, human-readable config/data format: one `key: value` entry
per line, explicit types, deterministic canonical output, and schemas written in
KVD itself.

## Repositories

| Path | Repository | What it is |
|---|---|---|
| `kvd-spec/` | [kvd-spec](https://github.com/key-value-document/kvd-spec) | Normative specification, guide, and conformance examples |
| `kvd-rs/` | [kvd-rs](https://github.com/key-value-document/kvd-rs) | Core Rust crate: parser, serializer, value model, schema validation, serde |
| `pykvd/` | [pykvd](https://github.com/key-value-document/pykvd) | Python bindings (PyO3 + maturin) |
| `json2kvd/` | [json2kvd](https://github.com/key-value-document/json2kvd) | JSON ↔ KVD CLI and library |
| `yaml2kvd/` | [yaml2kvd](https://github.com/key-value-document/yaml2kvd) | YAML ↔ KVD CLI and library |
| `kvd-lsp/` | [kvd-lsp](https://github.com/key-value-document/kvd-lsp) | Language server and VS Code extension |

Every implementation depends on the `kvd-rs` crate.

## Getting started

Clone everything in one step:

```sh
git clone --recurse-submodules https://github.com/key-value-document/context.git
cd context
```

If the repository is already cloned:

```sh
git submodule update --init --recursive
```

## Working in the submodules

Each submodule is a normal checkout with its own history and remotes. Make
changes, commit, and push inside the relevant submodule, then record the new
commit in this repository:

```sh
git submodule update --remote kvd-rs   # or commit inside kvd-rs/ yourself
git add kvd-rs
git commit -m "chore: update kvd-rs submodule"
```

Keep `kvd-spec/` and `kvd-rs/` checked out together: `kvd-spec` uses the path
dev-dependency `kvd-rs = { path = "../kvd-rs" }`.

Versions are independent per repository. In particular, `kvd-spec`'s version is
the specification version and does not follow the `kvd-rs` crate version.

## Further reading

See [AGENTS.md](AGENTS.md) for the repository map, dependency graph, release
automation, CI details, and the standard dependency-update workflow.
