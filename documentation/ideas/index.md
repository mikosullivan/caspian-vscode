# Ideas

~~~json
{"vibecode": {
	"doc": "ideas_index",
	"role": "brainstorm landing page — speculative direction, not committed scope. The V1 plan in ../v1.md is the authoritative scope.",
	"status": "brainstorm"
}}
~~~

Brainstorm material for the Caspian VSCode extension. **Not committed scope** — anything here that becomes load-bearing should graduate to the V1 plan or a later versioned plan. The line is: this directory captures direction, not commitment.

## What's here

- **[Formatter](formatter.md)** — detailed implementation thinking for the Format Document command: rule pipeline shape, TypeScript code sketch, string/comment masking pre-pass, settings shape. Predates the V1 plan; some of its conclusions are now reflected there, but the deeper implementation notes are still useful reference.
- **[Installation flow](installation.md)** — narrative walkthrough of the user installing the extension from cold. Includes the aspirational LSP-driven flow that's explicitly NOT V1; preserved as the V2+ direction.
- **[V2 ideas](v2.md)** — direction past V1: LSP, diagnostics, hover, go-to-definition, refactoring, the parser-driven features that don't ship in V1.
