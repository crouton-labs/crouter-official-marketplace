---
kind: knowledge
when-and-why-to-read: When about to grep for where something is declared, who calls it or what breaks if it changes in TypeScript, read this because text search answers these less exactly than the compiler.
short-form: Run `crtr tsym -h` before grepping for a symbol.
surfaces:
  - on: command
    match: ["grep *", "rg *", "git grep *"]
    at: preview
    gate:
      cwd:
        imatches: "^(?!/work(/|$))"
      projectFiles: tsconfig.json
---

Before grepping for a symbol — where it is declared, who calls it, what breaks if it changes — run `crtr tsym -h`. Its answers come from the TypeScript compiler, not text matching.

In a folder that holds several repositories (such as ~/Code/northlight-systems), `cd` into the repository or pass `--root <repository>`; `outline <repo>/src` picks the repository from the path. Grep logs, config and text as usual.
