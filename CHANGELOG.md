# Changelog

All notable changes to `oxc_parser` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.1] - 2026-12-30

### Fixed
- **ESTree numeric `Literal.value` serialization (`serialize.blood`, fixes #1):** `to_estree_json` now emits numeric `"value"` alongside `"raw"` for both `ExprKind.NumLit` and numeric `PropKey.Num` literals (integers such as `64`, `0x40`, `1_000`, `0b1010`, `0o755`, `1e5`, `1.` emit exact integer JSON numbers; fractional floats such as `1.25` and `.5` emit decimal JSON numbers; non-finite values emit `null` per JSON/ESTree).

## [0.2.0] - 2026-12-30

### Changed
- **Zero-clone lazy lexer & unified single-borrow hot path (`lexer.blood`):** Replaced per-token `str` cloning and `std.bytes.Bytes` scratch allocations with lazy span-based scanning (`next_token_lazy`, `scan_number_lazy`, `scan_string_lazy`, `scan_template_lazy`, `next_jsx_child_lazy`, `next_jsx_attr_value_lazy`, `continue_jsx_ident_lazy`) over a single `[u8]` slice borrow of `lex.source`. Unescaped strings, templates, identifiers, private identifiers, and JSX text require zero intermediate allocations during lexing, while public `Lexer` methods remain 100% compatible.
- **256-entry O(1) byte classification table (`lexer.blood`):** Added `ASCII_CLASS: [u8; 256]` encoding whitespace, line terminators, identifier start/continue, digits, hex digits, non-ASCII bytes, and unambiguous 1-byte punctuators so trivia skipping, ASCII identifier scanning, and 1-byte punctuator emission run inline in `next_token_lazy` without helper calls or redundant range checks.
- **Branch-minimal SWAR keyword lookup (`token.blood`):** Replaced string-based keyword matching with `keyword_from_bytes`, packing 2–11 byte identifier slices into `u32`/`u64` words and dispatching via integer `match` (zero temporary `str` objects, zero loops, zero function calls).
- **1-token parser lookahead cache & lazy payload extraction (`parser.blood`):** Removed duplicated `cur_str`/`cur_extra`/`cur_cooked_ok` fields from `Parser`, added a lightweight 1-token lookahead cache in `p_peek_token` / `p_advance` that bypasses `Lexer.checkpoint`/`Lexer.rewind` on non-escaped tokens, and avoided copying `cur_str`/`cur_extra` inside `p_checkpoint`/`p_rewind` when `!tok.escaped`.
- **Proportional AST arena pre-sizing & tight sub-vector capacities (`ast.blood`, `parser_stmt.blood`, `parser_expr.blood`, `parser_ts.blood`, `parser_jsx.blood`):** Added `AstArena.with_capacity_for(source_len, source_type)` and pre-sized `Program.body` to eliminate repeated `Vec` doubling reallocations and drastically cut Peak RSS on medium/large files. Used tight initial capacities for high-frequency small AST vectors (`TsEntityName.parts`, `VarDecl.decls`, single-parameter arrows, no-substitution template quasis, call arguments, formal parameters, and TS type parameter/argument lists).
- **Allocation-free speculative pre-filters (`parser_expr.blood`, `parser_jsx.blood`, `parser_ts.blood`, `parser_stmt.blood`):** Added zero-allocation byte pre-scans (`looks_like_paren_arrow` before `(` checkpoints, `looks_like_tsx_generic_arrow_fast` before TSX `<` checkpoints), 1-token pre-filtering in `looks_like_mapped_type`, modifier guards in `parse_formal_params` / `parse_class_elem`, and fast `</` checks in `parse_jsx_children`.
- **Numeric integer fast path & `LineIndex` scanning (`lexer.blood`, `span.blood`):** Added exact integer `u64 -> f64` fast path in `scan_number_lazy` bypassing `parse_f64` and `strip_underscores` for non-float literals; switched `LineIndex.build` to direct `[u8]` byte indexing with pre-sized line-start storage.
- **CI:** Added GitHub Actions workflow (`.github/workflows/ci.yml`) running `blood check`, VM and native tests, `blood lint`, and purity verification (`caps: []`, zero `unsafe`).

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood release of `oxc_parser` (`caps: []`, zero `unsafe`, native and `wasm32-unknown-unknown` compatible):
  - Full ECMAScript 2024, TypeScript, JSX/TSX, and `.d.ts` lexer with contextual re-lexing (RegExp vs division, template literal continuations, JSX text/attributes, TypeScript angle splitting).
  - Recursive-descent + Pratt expression parser with cover-grammar arrow functions, ASI, error recovery, and typed flat arena AST (`AstArena`).
  - ESTree JSON serializer (`to_estree_json`), pretty-printer (`print_ast`), and minifier (`minify_ast`).
