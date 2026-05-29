# caspian-vscode

VSCode extension for the [Caspian](https://github.com/mikosullivan/puck) language. Codename **Reepicheep** (sometimes "reep").

## What it does

- **Syntax highlighting** for `.casp` files via a static TextMate grammar. Works with no other Caspian install on the machine.
- **Format Document** (`Shift+Alt+F`) shells out to the `caspian fmt` CLI when Caspian is installed. The extension contains no parser of its own.

Anything richer — diagnostics, hover, go-to-definition, refactoring — is V2+ work, not V1. See [documentation/v1.md](documentation/v1.md) for the V1 scope and the explicit out-of-scope list.

## Status

Pre-1.0. The TextMate grammar exists; the Format Document plumbing has not been written yet.

## Layout

```
caspian-vscode/
├─ package.json                       # extension manifest
├─ syntaxes/
│  └─ caspian.tmLanguage.json         # TextMate grammar
├─ documentation/                     # project docs
│  ├─ index.md                        # docs landing
│  ├─ v1.md                           # V1 plan
│  ├─ syntax/                         # syntax-highlighting docs + preview
│  └─ ideas/                          # brainstorms (formatter, install, V2)
├─ .vscode/settings.json              # workspace token-color overrides
├─ CLAUDE.md                          # project guidance for Claude Code
└─ LICENSE
```

## License

MIT. See [LICENSE](LICENSE).
