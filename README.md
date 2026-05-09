# Lang-on-Lang

Small interpreter written in Omi for a tiny language with:

- `int name = 123`
- `str name = "text"`
- `print(name)`
- integer and string literals
- persistent variables in the interactive console

Files:

- `main.omi` - entrypoint, demo, REPL, module orchestration
- `common.omi` - token/result helpers and text utilities
- `lexer.omi` - source text to tokens
- `parser.omi` - tokens to simple AST dictionaries
- `runtime.omi` - AST execution and variable environment
- `sample.lol` - example program in the tiny language
- `interpreter.test.omi` - native Omi tests for lexer/parser/runtime
- `.omilint` - local lint config for this folder

Run:

```bash
omi run main.omi
```

Test:

```bash
omi test interpreter.test.omi
```

Lint:

```bash
omi lint . --config
```

The program prints lexer tokens and execution result for the demo and for each REPL line

# Why is it needed?

This "project" serves as a demonstration of the capabilities of the Omi language