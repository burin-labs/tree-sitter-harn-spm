# Upstream provenance

This repo is a Swift Package Manager wrapper around the in-tree Harn
tree-sitter grammar. The grammar lives in the main Harn repo; we vendor
its generated `parser.c` under `Sources/TreeSitterHarn/src/` so SPM can
build it without needing `tree-sitter-cli`.

## Upstream

- **Source:** [burin-labs/harn/tree-sitter-harn](https://github.com/burin-labs/harn/tree/main/tree-sitter-harn)
- **License:** see Harn repo `LICENSE-MIT` / `LICENSE-APACHE`

## Vendored commit

| Field | Value |
| --- | --- |
| Last reviewed commit | `de3291c8c43a695a4e2e75d62c966996dd21f0c2` |
| Harn release tag | `v0.10.205` |
| Provenance | re-vendored from the harn repo's `tree-sitter-harn/` tree at tag `v0.10.205` on 2026-12-24 |
| Latest harn-repo commit touching `tree-sitter-harn/src/parser.c` as of 2026-12-24 | `580e966898634f279f5d7d1deda31afdb991e893` |

When you re-vendor, update **Last reviewed commit** to the exact `harn` SHA
whose `tree-sitter-harn/src/parser.c` you copied in, and bump the date.

## How to re-vendor

```sh
# Set these to clean checkouts of both repositories.
HARN_REPO="/path/to/harn"
THIS_REPO="/path/to/tree-sitter-harn-spm"

# Regenerate the parser in the Harn checkout.
(cd "$HARN_REPO/tree-sitter-harn" && npx tree-sitter generate)
UPSTREAM_SHA="$(git -C "$HARN_REPO" rev-parse HEAD)"

# Copy the artifact + headers into this repo:
cp src/parser.c        "$THIS_REPO/Sources/TreeSitterHarn/src/parser.c"
cp src/tree_sitter/*.h "$THIS_REPO/Sources/TreeSitterHarn/src/tree_sitter/" 2>/dev/null || true
# If the grammar ships a custom scanner, copy that too:
[ -f src/scanner.c ] && cp src/scanner.c "$THIS_REPO/Sources/TreeSitterHarn/src/scanner.c"

# Record UPSTREAM_SHA and the current date in the provenance table above.
printf 'Vendored Harn commit: %s\n' "$UPSTREAM_SHA"
```

Review the diff carefully -- a multi-hundred-KB `parser.c` is the supply
chain. If you can't justify each chunk, do not commit it.

## Why this matters

Without this file, reviewers of a re-vendor PR have no way to know which
upstream commit produced the changes. That's how supply-chain attacks land
unnoticed in generated artifacts.

## Queries

`Sources/*/queries/` holds the upstream `queries/` files (highlights.scm, injections.scm) copied
byte-for-byte from the same **Last reviewed commit** as `parser.c`, so a
query never names a node the vendored parser cannot produce. SwiftPM ships
them in the target's resource bundle, where the Burin IDE loads its syntax
highlighting and language-injection rules. Re-vendor them together with the
parser.
