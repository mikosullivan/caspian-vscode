# Syntax highlighting

~~~json
{"vibecode": {
	"doc": "vscode-syntax",
	"role": "TextMate grammar for Caspian source files — the static asset that VSCode loads on activation to colorize .casp files. No parser, no Tree-sitter; pure regex-based pattern matching.",
	"key_concepts": ["textmate_grammar", "scope_names", "static_asset"],
	"working_source": "puck repo: vscode/syntax/syntaxes/caspian.tmLanguage.json"
}}
~~~

VSCode renders Caspian source via a **TextMate grammar** — a JSON file with regex patterns mapped to scope names. The grammar's working source currently lives in the [Puck repo](https://github.com/mikosullivan/puck) at `vscode/syntax/syntaxes/caspian.tmLanguage.json`; it will be copied into this project at `syntaxes/caspian.tmLanguage.json` when the extension scaffolding lands.

## Why TextMate, not Tree-sitter

TextMate grammars are the standard VSCode highlighting mechanism — `.tmLanguage.json` files ship in every language extension, VSCode renders them with no extra runtime, and the grammar is small enough to author by hand. Tree-sitter is the modern incremental-parsing alternative but adds ~600 KB to the extension and requires a Wasm runtime; the V1 extension stays TextMate-only.

The cost/benefit revisits in V2 — see [ideas/v2.md](../ideas/v2.md).

## Preview / test fixture

[lengthy-preview.html](lengthy-preview.html) is a rendered preview of the grammar applied to a representative Caspian source file. Use it as a visual reference when adding new syntax constructs to Caspian — the preview must update to reflect them.

## Related

- The Puck side's formatting spec: [puck.uno/documentation/ecoverse/formatting/](https://puck.uno/documentation/ecoverse/formatting/) — drives the Format Document command, which is a separate concern from highlighting.
- This project's [V1 plan](../v1.md) — the full V1 scope including how the grammar plugs into the extension manifest.
- This project's [V2 ideas](../ideas/v2.md) — what changes about highlighting (if anything) post-V1.
