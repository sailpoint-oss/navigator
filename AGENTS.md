# AGENTS.md

This file is the canonical agent context for Navigator.

## Project overview

**Navigator** is the public, org-neutral parse / index / `$ref` / validate layer of the OpenAPI toolchain. It owns parsing for Swagger 2.0 and OpenAPI 3.0–3.2 plus Arazzo, typed IR construction, pointers and ranges, multi-file `$ref` resolution, and parse-time validation.

Navigator is intentionally the lowest-level layer in this workspace:

- `tree-sitter-openapi` owns grammar and CST quality.
- `navigator` owns parse / index / ref / validation contracts.
- `barrelman` owns semantic / style / security rules and diagnostic packaging on top of Navigator.
- `telescope` owns editor and SDK experiences built on top of Navigator + Barrelman.
- `cartographer` and `barometer` are sibling consumers that read Navigator's document model.

Navigator carries no vendor-specific configuration knobs. Branded behaviour lives in downstream tooling, not here.

## Build and test

```bash
go test ./...
```

Optionally use a sibling-repo workspace `go.work` (gitignored):

```bash
go work init .
go work use ../barrelman ../cartographer ../telescope/server ../barometer
```

## Package layout

| Package | Import path | Role |
|---------|-------------|------|
| Core | `github.com/sailpoint-oss/navigator` | Parsing, indexing, single-file and cross-file resolution, workspace infrastructure, project facade. |
| Graph | `github.com/sailpoint-oss/navigator/graph` | Shared workspace graph substrate with built-in `raw`, `parse`, and `bind` stages used by downstream orchestrators. |

### Core package highlights

| Area | Key types and functions |
|------|--------------------------|
| Parsing | `Parse`, `ParseURI` (standalone, no CGO); `ParseContent`, `ParseTree` (tree-sitter) |
| Document model | `Document`, `PathItem`, `Operation`, `Schema`, `Components`, `Parameter`, `Response` |
| Indexing | `Index`, `PointerIndex`, `IndexCache` |
| Resolution | `ResolveRef` (local), `CrossFileResolver` (cross-file) |
| Workspace | `Project`, `Workspace`, `FileGraph`, `Discovery` |
| Sources | `DocumentSource`, `FilesystemSource`, `MemorySource` |
| Locations | `Loc`, `Range`, `Position`, `SemanticNode` |

## Working boundaries

- Do NOT add lint or rule-execution logic here. That lives in Barrelman.
- Do NOT add editor or LSP UX here. That lives in Telescope.
- Do NOT add vendor-specific config knobs. Navigator's TypeScript config schema is generic; branded toggles belong in downstream tooling.
- Source locations are first-class. The standalone parser provides approximate yaml.v3 line/column; the tree-sitter parser provides precise byte offsets. Both produce logically equivalent `*Index` output.

## Leak guard

`.github/leak-guard/` ships a salted-bloom filter + shape-only patterns + a small standalone Go scanner. PR CI fails on any hit. To install the pre-push hook locally:

```bash
./scripts/install-leak-guard-hooks.sh
```

## Releasing

- `.github/workflows/release.yml` runs on pushes to `main`.
- It bumps the next patch tag automatically and creates the GitHub Release.
- For compatibility-sensitive changes, run the `Downstream Smoke` workflow first and verify the anchors listed in `TOOLCHAIN_FIXTURE_MATRIX.md`.

Release-coordination guidance lives in:

- `TOOLCHAIN_BOUNDARIES.md` for ownership, bump order, and smoke checks
- `TOOLCHAIN_FIXTURE_MATRIX.md` for the cross-repo parity matrix

## Related repositories

This repo is part of a six-repo OpenAPI toolchain:

- [tree-sitter-openapi](https://github.com/sailpoint-oss/tree-sitter-openapi) — grammar and tree-sitter bindings
- [barrelman](https://github.com/sailpoint-oss/barrelman) — generic OpenAPI lint rules and plug-in surface
- [cartographer](https://github.com/sailpoint-oss/cartographer) — source-to-OpenAPI extractor for Go, Java, TypeScript, Python, C#
- [telescope](https://github.com/sailpoint-oss/telescope) — VS Code extension, language server, and CLI built on the above
- [barometer](https://github.com/sailpoint-oss/barometer) — live HTTP contract testing and Arazzo runner
