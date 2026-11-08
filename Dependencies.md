# Dependencies

![The dependency graph of a package, with web above storage above the files they share](https://raw.githubusercontent.com/adeptum-labs/spyc/master/docs/graph.svg)

`G` draws the dependencies of the project as boxes in layers: what depends on something is above it, and a dashed line
with a number, the files behind it, runs from each box to the ones it depends on. A box is a package or directory with
everything below it rolled up; `Enter` goes into one and shows its parts, and below the deepest package the boxes are the
files. A box that is in a cycle is marked in yellow, and what the project does not contain is counted on the box, not
drawn. Java and Kotlin are drawn as packages, and Python, JavaScript, TypeScript, TSX, Go, Rust, C and C++ as directories.
The graph is built in the background after the symbols; `G` says `Reading imports` until it is ready, and shows it as soon
as it is.

## Impact

![The impact of the pricing box: api, web, billing and cart depend on it and are marked, and the other boxes are dim](https://raw.githubusercontent.com/adeptum-labs/spyc/master/docs/impact.svg)

`i` answers what a change would reach. With a box selected, the first press marks every box that depends on it, directly
or through others, and the lines between them; everything else turns dim. The top line counts them, such as
`2 dependents in all`. The second press marks the other way, everything the box depends on, directly or through others.
In the picture `pricing` is selected: `billing` and `cart` use it directly and `api` and `web` through them, so
the four are marked and the lines between them are bright, while `accounts`, `search`, `catalog`, `payments`, `storage` and
`money` are dim. The third press turns it off. The marks follow the selection, so the arrow keys and `Tab` show the impact of the next
box, and going into a box or out of it turns them off.

Only the boxes of the level that is drawn are counted. A box in a cycle reaches the others in the cycle in both
directions, so they are always among its dependents.

## Tests

The graph shows the code of the project without its test files. `t` switches to the graph with them, and back; the top
line tells which is shown. A file is a test when it is in a `test`, `tests`, `__tests__`, `spec` or `specs` directory, or is
named like one: `test_x.py`, `x_test.py`, `x_test.go`, `x.test.ts`, `x.spec.ts`, `XTest.java`, `XTests.kt`. A project
without test files has no `t`.

## How each language is read

- **Java and Kotlin:** imports, and classes of the same package (or of a wildcard-imported package) that a file uses by
  name.
- **Python:** a module is found by the end of its dotted path, from the directory of the importer upwards first; relative
  imports are followed and the standard library is not counted.
- **JavaScript, TypeScript, TSX:** relative imports only (`./x`, `../y`, `x.js` for `x.ts`, directory `index` files).
- **Go:** an import is matched to a package through the `go.mod` files of the project (without any, by the end of its
  path) and reaches the files of the package that declare a name the file uses. The tests of a package (`_test.go`) are
  drawn between files but not between directories, because Go lets them import packages that import the package back.
- **Rust:** `mod` lines and `crate::`, `self::` and `super::` paths lead to the module files. A crate is named by its
  `Cargo.toml`, so the crates of a workspace find each other.
- **C and C++:** includes are found beside the file, in `include`, `inc` and `src` directories of it or above it, and by
  the end of their path. A system header such as `<stdio.h>` is not counted.

## Limits

- Reflection, dependency injection, dynamic loading, macros and imports whose name is computed are invisible.
- Java and Kotlin: a class written by its full name in the code without an import gives no edge; an import of a Kotlin
  top-level function, extension function or type alias reaches the package but not a class; a variable or a type
  parameter that shares its name with a class of the same package can add an edge that is not there.
- JavaScript and TypeScript: path aliases (`tsconfig` paths, `@/x`, `~/x`) are not followed and count as external, and so
  do Node's built-in modules.
- Go: `replace` directives are not read; a project without a `go.mod` in view matches imports by the end of their path.
- Rust: an import is drawn to the file of the module, not to the item in it; a module and the children it re-exports show
  as a cycle, which is real coupling; `#[path]` and `extern crate` are not followed.
- C and C++: only includes are drawn, so a `.cpp` is not linked to the `.h` it implements; `-I` paths and
  `compile_commands.json` are not read, and an include named by a macro is invisible.
- Files over 1 MB are skipped, and a file counts at most 5,000 imports and 100 classes.
