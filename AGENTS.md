# AGENTS.md

Context for agents working across the KVD ecosystem.

KVD (Key-Value Document) is an opinionated, human-readable config/data
format: one `key: value` entry per line, explicit types, deterministic
canonical output, and schemas written in KVD itself.

## Repository map

This repository aggregates the active KVD repositories as Git submodules.
All of them live under the `key-value-document` GitHub organization.

| Path | GitHub | Role |
|---|---|---|
| `kvd-spec/` | `key-value-document/kvd-spec` | Normative specification, guide, and conformance examples. CI parses every spec example with `kvd-rs`. Versioned independently of `kvd-rs` (its version is the spec version). |
| `kvd-rs/` | `key-value-document/kvd-rs` | Core Rust implementation: value model, parser, serializer, error model, §9 schema validation, optional serde support. Published to crates.io. |
| `pykvd/` | `key-value-document/pykvd` | Python bindings for `kvd-rs` via PyO3 + maturin (`abi3-py311`). Published to PyPI. |
| `json2kvd/` | `key-value-document/json2kvd` | CLI and library converting JSON ↔ KVD. |
| `yaml2kvd/` | `key-value-document/yaml2kvd` | CLI and library converting YAML ↔ KVD. |
| `kvd-lsp/` | `key-value-document/kvd-lsp` | Language server (LSP over stdio) plus the VS Code extension in `editors/vscode/`. |

Dependency graph:

```
                 kvd-spec (examples)
                       |
                       v
  pykvd ────────>   kvd-rs   <──────── kvd-lsp
  json2kvd ─────>     ^
  yaml2kvd ─────>     |
```

Every implementation depends on the `kvd-rs` crate. When `kvd-rs` changes,
the downstream repositories may need a dependency bump.

## Working with submodules

```sh
# Clone everything at once
git clone --recurse-submodules https://github.com/key-value-document/context.git
cd context

# After pulling, sync submodule checkouts
git submodule update --init --recursive

# See which commits the parent repo pins
git submodule status

# Move a submodule to its latest upstream commit (then commit the pointer)
git submodule update --remote kvd-rs
git add kvd-rs
git commit -m "chore: update kvd-rs submodule"
```

`kvd-spec/Cargo.toml` currently uses a path dev-dependency
`kvd-rs = { version = "1.2.0", path = "../kvd-rs" }`. It only resolves when
the `kvd-rs` submodule is checked out next to `kvd-spec`. Keep the two
submodules checked out together.

## Toolchain and conventions

- Rust: edition 2024, MSRV 1.85.0 (`rust-version` in each `Cargo.toml`).
- Python: `>=3.11`, maturin build backend, PyO3 `abi3-py311`.
- CI runners are pinned to `ubuntu-26.04`; Rust CI jobs use the
  `rust:1-trixie` container.
- Versions are semver. Dependency-only updates get a patch bump.
- Releases are annotated tags named `vX.Y.Z`, matching the package version.
- crates.io and PyPI versions are immutable: never reuse or move a tag.
- Do not commit build output (`target/`, `dist/`, `node_modules/`, `.vsix`).

### Versioning

Each repository has its own version line; do not assume they move together.

- `kvd-rs`, `json2kvd`, `yaml2kvd`, `kvd-lsp`: crate versions.
- `pykvd`: Python package version; must equal the release tag.
- `kvd-lsp`: the crate version is mirrored in `editors/vscode/package.json`
  and `editors/vscode/package-lock.json`.
- `kvd-spec`: the **spec version** (currently 1.1.0), independent of the
  `kvd-rs` crate version. Updating the `kvd-rs` dev-dependency does not bump
  `kvd-spec` and does not require a release or tag.

## Standard task: update dependencies and bump a version

Run these steps inside the affected repository:

1. Update the `kvd-rs` requirement in `Cargo.toml` (and other direct
   dependencies) to the new versions.
2. Refresh the lockfile: `cargo update`.
3. Bump the package version:
   - Rust crates: `Cargo.toml` (lockfile follows via `cargo update -p <crate>`).
   - `pykvd`: also `pyproject.toml`; keep it equal to the tag.
   - `kvd-lsp`: also `editors/vscode/package.json`,
     `editors/vscode/package-lock.json` (two occurrences), and add a
     `editors/vscode/CHANGELOG.md` entry.
   - `kvd-spec`: no version bump; only the `Cargo.lock` entry for the path
     dev-dependency may change.
   - Update the version shown in the README install snippet when present.
4. Verify locally:

   ```sh
   cargo fmt --check
   cargo test
   cargo clippy --all-targets -- -D warnings
   cargo build --release
   ```

   For `pykvd`, build and test the wheel instead:

   ```sh
   maturin build --out dist
   pip install --force-reinstall dist/*.whl
   python -m pytest tests/ -q
   ```

5. Commit, tag, and push:

   ```sh
   git add -A
   git commit -m "chore: bump version to X.Y.Z"
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin main
   git push origin vX.Y.Z
   ```

6. Watch the workflows:

   ```sh
   gh run list --limit 3
   gh run watch <run-id> --exit-status
   ```

## Release automation

| Repository | Workflow | Trigger | Effect |
|---|---|---|---|
| `kvd-rs` | `release.yml` | tag `v*` | `cargo publish` to crates.io |
| `json2kvd` | `release.yml` | tag `v*` | `cargo publish` to crates.io |
| `yaml2kvd` | `release.yml` | tag `v*` | `cargo publish` to crates.io |
| `kvd-lsp` | `release.yml` | tag `v*` | `cargo publish` to crates.io |
| `pykvd` | `publish.yml` | tag `v*` | PyPI Trusted Publishing (OIDC) |
| `kvd-spec` | — | — | No release; CI only |

## CI summary

- `kvd-rs`, `json2kvd`, `yaml2kvd`: `cargo fmt --check`, `cargo test`,
  `cargo clippy --all-targets -- -D warnings`, release build, package.
- `kvd-spec`: `cargo test` only (spec-example drift check).
- `pykvd`: maturin wheel build, install, import smoke test, `pytest`.
- `kvd-lsp`: no CI workflow — run the checks locally before tagging.
- `kvd-rs` additionally runs a `cargo-fuzz` job.

## Gotchas

- `pykvd`'s publish workflow fails if the tag version does not equal
  `pyproject.toml`'s `project.version`.
- `kvd-spec`'s path dependency requires the sibling `kvd-rs` checkout;
  do not remove it without confirming the published crate is sufficient.
- `kvd-lsp` releases only the Rust crate; the VS Code extension in
  `editors/vscode/` is versioned alongside it but packaged separately.
- After updating a submodule, the parent `context` repository records the
  new commit pointer; commit and push that pointer separately.
