## Cursor Cloud specific instructions

This is **QuickJS**, a small embeddable ES2023 JavaScript engine written in C. There is no package manager — all dependencies are vendored.

### Build & test

- Build: `make -j$(nproc)` (produces `qjs`, `qjsc`, `libquickjs.a`, `run-test262`, examples, and shared libs)
- Test: `make test` (runs the built-in JS test suite via `./qjs`)
- Clean: `make clean`
- Microbench: `make microbench`

### Running

- REPL: `./qjs` (interactive JavaScript shell)
- Evaluate code: `./qjs -e 'console.log("hello")'`
- Run a file: `./qjs path/to/script.js`
- Use `--std` flag to load the `std` and `os` modules
- Use `--bignum` flag for BigFloat/BigDecimal extensions
- Bytecode compiler: `./qjsc` (compiles JS to C source; the C source is then compiled with gcc to produce a standalone binary)

### Caveats

- The `qjs` REPL uses interactive terminal features (line editing, syntax highlighting). Piping stdin to `./qjs` will trigger REPL mode with ANSI escape codes. Use `./qjs -e '...'` or `./qjs script.js` for non-interactive execution.
- `qjsc -e -o output.c input.js` produces a **C source file**, not a standalone binary. To get a binary, either omit `-e` (e.g. `./qjsc -o output input.js`) or compile the generated C with gcc.
- No external service dependencies — the entire project is self-contained C code.
- System requirements: `gcc` (or `clang`) and `make` only.
