# Caspian VSCode extension docs

~~~json
{"vibecode": {
	"doc": "vscode_extension_docs_index",
	"role": "documentation landing page for the Caspian VSCode extension project. Pointers to the V1 plan, syntax-highlighting docs, and brainstorm material.",
	"project": "caspian_vscode_extension_codename_reepicheep_or_reep",
	"github": "https://github.com/mikosullivan/caspian-vscode"
}}
~~~

Documentation for the **Caspian VSCode extension** — codename **Reepicheep**
(a.k.a. "reep"). The extension provides editor support for `.casp` files: syntax highlighting (always-on, no dependencies) and a Format Document command (shells out to `caspian fmt` if Caspian is installed).

The extension lives in its own repository so it can ship independently to the VSCode Marketplace with no Puck install required.

## What's here

- **[V1 plan](v1.md)** — the official scope of what V1 ships, the out-of-scope list, the format-document command walkthrough, and the install story.
- **[Syntax highlighting](syntax/)** — TextMate grammar docs and the preview/test fixture.
- **[Ideas](ideas/)** — brainstorm material: formatter implementation details, install-flow narrative, V2+ direction.

## Relationship to Puck

Caspian itself lives at [github.com/mikosullivan/puck](https://github.com/mikosullivan/puck). This extension is a thin shell around it — it does not import Puck code, does not parse Caspian, and does not run a language server. Syntax highlighting works without any Caspian install; Format Document requires `caspian fmt` on PATH.

The TextMate grammar's working source currently lives in the Puck repo at `vscode/syntax/syntaxes/caspian.tmLanguage.json` and will be synced into this project when the extension scaffolding lands.
