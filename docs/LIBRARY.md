# The adaC standard library

Source: `library/`. Registry: `library/MODULES`. Layers follow Rust: **core** (no heap, no OS),
**alloc** (needs the heap), **std** (needs the OS; `std::...` also reaches `core` and `alloc`).

## Using it

Prelude modules are always available. Optional modules are compiled into the program only when imported
with `use` or `import` (both `::` and `.` separators are supported):

```c
use std::math;                  // module core/math
use std::collections::Stack;    // item path: resolves to alloc/collections/stack
use std::collections;           // every optional module in alloc/collections
use alloc::rc::Rc;              // explicit layer

import std::pc;                 // `import` also loads embedded standard library modules
import std.web;                 // dot separator works as well
import mylib;                   // searches relative path, libs/, lib/, and -L <dir>
import "helpers/util.adac";     // explicit relative or absolute file path
```
An unknown standard library path is an error: `unresolved import 'std::foo' (no such library module)`.
There are no isolated namespaces yet: imported classes are global, so a program must not define a class
with the same name as a module it imports.

## Prelude (always loaded)

| Module | Provides |
|---|---|
| `std/sys` | process start-up, handles, `__write`, UTF-8 console output & input (`CP 65001`), the exception handler chain |
| `std/io` | `print`, `println`, `printf` back-ends and `read`, `readInt`, `readFloat`, `readLine` |
| `core/error` | `Exception`, `RuntimeException`, `instanceof` support |
| `core/panic` | fatal runtime errors (null, bounds, division by zero, unhandled exception) |
| `core/str` | `length`, `equals`, `indexOf`, `contains`, `startsWith`, `endsWith`, `isEmpty`, `toInt`, `toFloat` |
| `core/num` | `abs`, `min`, `max`, `pow(base, intExp)` |
| `core/fmt` | number to text (`%d`, `%f`, `%x`...) |
| `core/dispatch` | calls through interfaces |
| `alloc/string` | `+`, `substring`, `trim`, `toUpperCase`, `toLowerCase`, `replace`, `split`, `repeat`, `toString` |
| `alloc/array` | matrices `new T[n][m]` |
| `alloc/collections/list` | `List<T>` |
| `alloc/collections/map` | `Map<String, V>` |
| `alloc/allocator_gc` / `allocator_manual` | the allocator for the chosen memory mode |

## Optional modules

| `use` / `import` path | Types | Main API |
|---|---|---|
| `std::math` | `Math`, `Int` | `Math.PI E LN2 LN10`, `floor ceil round trunc sin cos tan exp ln log10 pow hypot toRadians toDegrees gcd lcm clamp clampf signum`, `Int.MAX`, `Int.MIN` |
| `std::char` | `Char` | `isDigit isAlpha isAlnum isUpper isLower isSpace toUpper toLower toDigit fromDigit` |
| `std::option` | `Option<T>` | `new Option<T>()` (None), `new Option<T>(v)` (Some); `isSome isNone unwrap unwrapOr set clear` |
| `std::result` | `Result<T>` | `ok(v)`, `fail(msg)`, `isOk isErr error unwrap unwrapOr` |
| `std::string_builder` | `StringBuilder` | `append appendChar appendInt appendFloat length isEmpty clear toString` |
| `std::collections::Stack` | `Stack<T>` | `push pop peek size isEmpty clear` |
| `std::collections::Queue` | `Queue<T>` | `enqueue dequeue peek size isEmpty` |
| `std::collections::Set` | `Set` (of String) | `add contains remove size isEmpty items clear` |
| `std::boxed::Box` | `Box<T>` | `get set` |
| `std::rc::Rc` | `Rc<T>` | `clone get set strongCount drop` |
| `std::time` | `Time` | `nowMillis()`, `sleep(ms)` |
| `std::fs` | `Fs` | `exists(path)`, `readToString(path)` (null on failure), `writeString(path, text)` |
| `std::pc` | `Pc` | Static OS & PC helpers: `sleep(ms)`, `exit(code)`, `uptimeMs()`, `beep(freqHz, ms)`, `run(cmd)` (exit code), `exec(cmd)` (stdout), `open(target)`, `env(name)`, `setEnv(name, val)`, `cwd()`, `cd(path)`, `mkdir(path)`, `rmdir(path)`, `rm(path)`, `mv(src, dst)`, `cp(src, dst)`, `exists(path)`, `isDir(path)`, `ls(dir)`, `hostname()`, `user()`, `cpuCores()`, `ramTotalMB()`, `ramFreeMB()`, `alert(title, msg)`, `confirm(title, msg)`, `mouseX()`, `mouseY()`, `setMouse(x, y)`, `windowTitle()`, `clipboardGet()`, `clipboardSet(text)` |
| `std::db` | `Database`, `Db`, `DbTable`, `Sqlite` | Embedded persistent DB: `Db.open(path)` / `Database.open(path)` / `new Database(path)`, `autoSave(bool)`, `save()`, `commit()`, `load()`, `close()`; KV (`set`, `get`, `has`, `del`, `keys`); Tables (`createTable`, `tables`, `insert`, `insertRow`, `selectAll`, `where`, `updateWhere`, `deleteWhere`, `count`); simple SQL (`exec(sql)`, `query(sql)`); optional `Sqlite` (`isAvailable()`, `open(path)`, `exec(sql)`, `close()` via `sqlite3.dll`) |
| `std::web` | `Web`, `WebApp`, `HttpRequest`, `Json` | HTTP/1.1 server & client via `ws2_32.dll`: `Web.listen(port)` → `WebApp` (`next()`, `req()`, `status(code)`, `header(k, v)`, `send(ct, body)`, `text(body)`, `html(body)`, `json(body)`, `sendFile(path)`, `redirect(url)`, `close()`); `HttpRequest` (`method`, `path`, `rawUrl`, `body`, `headers`, `queries`, `is(m, p)`, `startsWith(m, prefix)`, `param(prefix)`, `query(key)`, `header(name)`); client `Web.get(ip, port, path)`; `Json` (`escape(s)`, `str(s)`, `obj(k, v)`, `fromMap(m)`, `fromList(rows)`, `parse(raw)`) |
| `std::ui` | `Ui`, `UiApp`, `UiElement` | Native Win32 + anti-aliased DIB + ClearType GUI (no Chromium): `Ui.window(title, w, h)` → `UiApp` (`loop()`, `css(rules)`, `loadCss(path)`, widgets `card()`, `row()`, `column()`, `title(t)`, `label(t)`, `button(t)`, `input(ph)`, `toggle(label, init)`, `badge(t)`, `progress(pct)`, `divider()`, `spacer(px)`). Supports literal CSS (`window`, `.class`, `#id`, `:hover`, `:active`, `:focus`, `linear-gradient`, `box-shadow`, `border-radius`) and inline fluent styling (`.cls()`, `.id()`, `.bg()`, `.gradient()`, `.hoverBg()`, `.activeBg()`, `.color()`, `.radius()`, `.border()`, `.padding()`, `.paddingXY()`, `.margin()`, `.gap()`, `.width()`, `.height()`, `.size()`, `.fontSize()`, `.bold()`, `.font()`, `.align()`, `.shadow()`, `.asRow()`, `.asColumn()`, `.center()`), plus state/events (`text()`, `setText()`, `checked()`, `setChecked()`, `value()`, `setValue()`, `clicked()`, `changed()`, `submitted()`) |
| `std::unicode` | `Utf8` | UTF-8 & UTF-16LE Unicode helpers: `len(s)`, `at(s, idx)`, `codepointAt(s, idx)`, `fromCodepoint(cp)`, `sub(s, start, end)`, `popChar(s)`, `chars(s)`, `seqLen(byte)`, `byteOffset(s, idx)`, `toUpper(s)`, `toLower(s)`, `isValid(s)`, `toUtf16(s)`, `utf16Len(wptr)`, `fromUtf16(wptr)` |

Prelude collections:
* `List<T>`: `add push_back get set insert removeAt pop size isEmpty clear indexOf contains`, `l[i]`, `l[i] = x`.
* `Map<String,V>`: `put get has remove size isEmpty clear keys`, `m["k"]`, `m["k"] = v`.

## Writing a library module

1. Add `library/<layer>/<name>.adac` (a class with static members, or a generic class `class Name<T>`).
2. Register it in `library/MODULES` (`opt` for optional modules).
3. Add a test in `tests/library/` and run `python3 tests/harness/compiletest.py --bless <name>`.
Library code may use the intrinsics (`__winapi`, `__call`, `__peek8`, `__poke8`, `__peek64`, `__poke64`, `__memcpy`, `__sp`, `__gbegin`, `__gend`, `__strlen`, `__str_from`) and the `__alloc` family.
