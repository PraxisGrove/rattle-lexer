# rattle-lexer

Compiler & DSL frontend primitives: UTF-8 `Span`, $O(\log L)$ `LineIndex`, zero-copy `Cursor`, `PrattParser` operator-precedence engine & caret `Diagnostic` renderer — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_lexer`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_lexer_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
