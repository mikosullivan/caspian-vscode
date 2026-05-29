# CLAUDE.md

~~~json
{"vibecode": {
	"doc": "claude-md",
	"role": "project-guidance file for Claude Code: repo overview, layout, build/test commands, conventions, and design principles to honor when editing this codebase",
	"project": "caspian_vscode_extension_codename_reepicheep_or_reep",
	"key_concepts": ["thin_shell_no_parser_inside_the_extension",
		"shells_out_to_caspian_fmt_for_formatting",
		"syntax_highlighting_via_static_textmate_grammar",
		"no_lsp_no_diagnostics_no_in_extension_parsing_in_v1"]
}}
~~~

This file provides guidance to Claude Code (claude.ai/code) when working in this repository.

## Cross-project AI preferences

User-level AI collaboration preferences live in [~/CLAUDE.md](/home/miko/CLAUDE.md) — communication style, workflow cadence, writing conventions, and engineering principles that travel with Miko across every project. Claude Code reads that file automatically. This project's CLAUDE.md (the one you're reading) only covers things specific to this codebase.

## What this repo is

The **Caspian VSCode extension** — codename **Reepicheep** (sometimes "reep"). A small VSCode extension that gives Caspian source files syntax highlighting and a Format Document command. Lives at [github.com/mikosullivan/caspian-vscode](https://github.com/mikosullivan/caspian-vscode), publishes to the VSCode Marketplace as a separate artifact from Puck itself.

The extension is **deliberately tiny**. It does two things and only two things:

- **Syntax highlighting** via a static TextMate grammar (no parser, no Tree-sitter, no language server).
- **Format Document** by shelling out to `caspian fmt -` on the user's `caspian` CLI install.

The extension contains no Caspian parser, no LSP server, no diagnostics, no hover, no go-to-definition. Those are V2+. See [documentation/v1.md](documentation/v1.md) for the V1 scope and the out-of-scope list.

## Relationship to Puck

Caspian itself lives at [github.com/mikosullivan/puck](https://github.com/mikosullivan/puck) (working copy at `/home/miko/projects/puck/ecoverse/working`). This extension is a separate project so it can ship independently — install the extension from the marketplace with no Puck install required (syntax highlighting works without Caspian); Format Document needs `caspian fmt` on PATH.

The extension never imports Puck code or talks to a Puck process. It either uses a static grammar file (highlighting) or shells out via `child_process.spawn` (formatting). Anything more coupled would defeat the "first contact" install story.

## Build, run, test

TBD — the extension scaffolding hasn't been set up yet. When it lands:

- **Build**: `npm run build` (compile TS → JS in `out/`).
- **Test**: `npm test` (formatter rule fixtures + extension activation test).
- **Package**: `vsce package` (produces a `.vsix` for marketplace upload).

Until then this section is a placeholder.

## Repo layout (planned)

```
caspian-vscode/
├─ package.json                  # extension manifest (TBD)
├─ src/
│  ├─ extension.ts               # activate(); registers formatter provider
│  ├─ formatter.ts               # formatCaspian() + rule pipeline
│  └─ rules/                     # one file per formatter rule
├─ syntaxes/
│  └─ caspian.tmLanguage.json    # TextMate grammar (already exists in puck repo; copy in)
├─ language-configuration.json   # comment chars, bracket pairs, etc.
├─ tests/formatter/              # input/expected fixture pairs per rule
├─ documentation/                # project docs
│  ├─ index.md                   # overview
│  ├─ v1.md                      # V1 plan
│  ├─ syntax/                    # syntax-highlighting docs + preview
│  └─ ideas/                     # brainstorms
└─ tsconfig.json
```

The TextMate grammar currently lives in the Puck repo at `vscode/syntax/syntaxes/caspian.tmLanguage.json` and will need to be copied in when the extension scaffolding lands. The Puck repo's copy stays as the working source-of-truth while the grammar evolves; a future automation can sync it on release.

## Conventions

These follow the Puck conventions for consistency between the two projects:

- **Vibecode blocks** at the top of every doc section. JSON heredoc-style; canonical when prose disagrees.
- **Header sentence case.** First word capitalized, proper nouns capitalized, the rest lower.
- **No heading numbers.** H2/H3+ are plain titles.
- **Markdown links in prose** use relative paths from the file being edited.
- **Caspian code fences** use `~~~caspian`, not three backticks.
- **JSON files use 2-space indent.** Everything else uses tabs (TypeScript, Markdown, etc.).
- **Field names use underscores; file names use dashes.** Same convention as Puck.
- **MIT license.**

## Design principles to honor when proposing changes

- **Thin shell.** The extension never parses Caspian. Formatting shells out to the CLI. If a feature would require building a Caspian parser inside the extension, push back: that's V2+ LSP work, not V1 scope.
- **No nanny code.** Standard Puck principle — see [~/CLAUDE.md](/home/miko/CLAUDE.md). Surface safe defaults, but don't block legitimate developer choices.
- **First-contact friendly.** A user who has never installed Caspian should still get a clean syntax-highlighting experience when they install the extension. Format Document degrades gracefully (clear "Caspian formatter not available" notification) rather than failing silently or noisily.
- **No bolt-on additions.** Anything beyond syntax highlighting + Format Document needs deliberate scope review. See the out-of-scope list in [documentation/v1.md](documentation/v1.md).
- **Surface conflicts; don't pick winners.** Same as Puck — when extension behavior and Caspian CLI behavior diverge, flag both sides.
