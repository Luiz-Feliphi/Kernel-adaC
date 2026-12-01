# adac_driver

The command line program: parses CLI options (`-o`, `--check`, `--strict`, `-L`/`--lib-path`, `--stdin-name`, `--tokens`, `--dump-prelude`), resolves local `import` files (`libs/`, `lib/`, `-L`), selects `use`/`import` standard library modules, and orchestrates all compiler stages (`rustc_driver`).
