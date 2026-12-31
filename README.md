# Precono Scoop bucket

Scoop manifests for [Precono](https://www.precono.org/), the shared schema for
harmonized diagnostics and logging channels.

## Install

```sh
scoop bucket add precono https://github.com/precono/scoop-bucket
scoop install precono
```

The manifest installs `precono`, `preconod`, `precono-lsp` and `precono-mcp`.
`bucket/precono.json` is kept in sync with the latest
[precono-rs release](https://github.com/precono/precono-rs/releases) by a
scheduled workflow.

## License

MIT
