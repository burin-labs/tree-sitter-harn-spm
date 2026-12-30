# tree-sitter-harn-spm

Swift Package Manager wrapper for the
[Harn tree-sitter grammar](https://github.com/burin-labs/harn/tree/main/tree-sitter-harn).

## Usage

Add this package to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/burin-labs/tree-sitter-harn-spm.git", from: "0.2.0")
]
```

Then add `TreeSitterHarn` as a dependency of your target.

## Provenance

The vendored `parser.c` is generated from the Harn grammar. See
[`UPSTREAM.md`](./UPSTREAM.md) for the source repo, last-reviewed commit,
and re-vendoring procedure.

## Security

See [`.github/SECURITY.md`](./.github/SECURITY.md) for the disclosure
channel.

## License

The wrapper and the grammar it vendors from
[`burin-labs/harn`](https://github.com/burin-labs/harn) are both licensed under
either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
