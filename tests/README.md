# tests/

* `harness/compiletest.py` — the test runner (`make test`); `harness/emu.py` runs generated `.exe` files in the
  Unicorn CPU emulator with a simulated `KERNEL32`.
* `ui/run-pass/` — programs that must compile and print the expected `.out` (stdin from `.in`).
* `ui/compile-fail/` — programs that must be rejected; `// error-pattern: TEXT` lines name the expected diagnostics.
* `ui/compile-pass/` — programs that must compile.
* `ui/examples/` — expected output of console programs in `examples/` (including `examples/modules/main.adac`).
* `library/` — one test per core/alloc/time/fs standard-library module.

`python3 tests/harness/compiletest.py [--bless] [filter]` — `--bless` records the output of tests that have no `.out` yet.

Note: OS/GUI/network modules that dynamically load external Windows DLLs (`std::pc`, `std::db` with `Sqlite`,
`std::web` via `ws2_32.dll`, `std::ui` via `user32`/`gdi32`) require real Windows and are verified with
`adac --check` and native execution rather than the Unicorn `KERNEL32`-only emulator.

See also `editors/vscode/test/` for the VS Code extension test suites (`grammar.test.js`,
`diagnostics.test.js`, `extension.test.js`).
