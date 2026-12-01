# src/

Build tools used to compile `adac` (parallel to Rust's `src/` tools):

* `src/tools/embed/embed.c` — Active build tool used by `Makefile` and `build.bat` to embed `library/` (listed in `library/MODULES`) into `build/library_data.c`.
* `src/*.c`, `src/*.h` — Legacy v1.0 single-directory compiler sources retained from before the stage-by-stage reorganization into `compiler/adac_*`. Active compiler development and builds use `compiler/`.
