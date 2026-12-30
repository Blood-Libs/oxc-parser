# Notice & Attribution

`oxc_parser` is an independent pure-Blood (`v0.0.26`) implementation of a JavaScript (ECMAScript 2024), TypeScript, and JSX/TSX lexer, recursive-descent + Pratt parser, typed arena AST, ESTree JSON serializer, and pretty-printer/minifier.

## Upstream Reference

- **Repository:** <https://github.com/oxc-project/oxc>
- **Studied crates:** `crates/oxc_span`, `crates/oxc_ast`, `crates/oxc_parser`
- **Upstream commit studied:** `3f5c32d4f7161bf67f80da673aefb5c986260b23` (`feat(minifier): inline arrow IIFEs that read an effectful argument repeatedly (#32570)`)
- **Upstream License:** MIT License
- **Upstream Copyright:**
  - Copyright (c) 2024-present VoidZero Inc. & Contributors
  - Copyright (c) 2023 Boshen

## Independent Port Note

All `.blood` source files in this repository were authored independently in idiomatic Blood (`caps: []`, `0 unsafe`, flat `Vec`-backed typed-ID arena AST) guided by OXC's architecture (pull lexer with contextual re-lexing, grammar context flags, checkpoint/rewind speculative parsing, ESTree node taxonomy, and parser test cases). No Rust code or upstream binaries are redistributed in this repository.
