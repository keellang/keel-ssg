# keel-ssg

A pure-Keel static page generator written in [Keel v1.2.0](https://github.com/keellang/keel) with zero external dependencies beyond bundled `std`. Powers the official Keel website at [keellang.github.io](https://keellang.github.io).

## Features

- Front-matter metadata parser (`---` `key: value` headers)
- Pure-Keel Markdown renderer (headings with slugs, fenced code blocks with build-time `keel` syntax highlighting, tables, blockquotes, lists, inline `**bold**`, `*italic*`, `` `code` ``, `[links](url)`, and explicit `<!-- raw -->` HTML blocks)
- Safe layout templating (`{{key}}` HTML-escaped by default, `{{{key}}}` for trusted HTML)
- Automatic ordered navigation (`nav` + `order` front-matter) and recursive binary/text static asset copying

## Usage

```sh
keel build --release
./target/release/keel_ssg build path/to/site path/to/out
```

Expected site layout:

```text
site/
├── content/      # *.md pages with optional --- front-matter
├── templates/    # base.html (and optional per-page layouts)
└── static/       # static assets copied verbatim (CSS, SVG, WASM, JS, etc.)
```

## Test

```sh
keel test
```

## License

MIT + NO CLAUDE License (MITNC-1.0, `LicenseRef-MITNC-1.0`) — see [LICENSE](LICENSE).
