# Changelog

## 0.2.0
* Syntax highlighting for `import` with `::` and `.` module paths (`import std::pc;`, `import std.web;`, `import mylib;`).
* Added standard library classes to syntax highlighting (`Pc`, `Db`, `Database`, `DbTable`, `Sqlite`, `Web`, `WebApp`, `HttpRequest`, `Json`, `Ui`, `UiApp`, `UiElement`, `Utf8`).
* Highlighting for Unicode escape sequences (`\uXXXX` and `\UXXXXXXXX`) in strings and character literals.
* Added `adac.libPath` setting to pass `-L <dir>` to the compiler during checking and building.
* Added snippets for `std::pc`, `std::db`, `std::web`, `std::ui`, and `std::unicode`.

## 0.1.0
* Syntax highlighting for adaC (keywords, types, library classes, directives, `use`, `for ... to`, printf placeholders).
* Live error and warning checking through `adac --check --stdin-name` (works on unsaved text).
* Snippets for the whole language.
* Commands: check, build and run the current file.
