# Keys

`?` shows this reference inside spyc too.

| Keys | What they do |
|---|---|
| `f` | Find a file by name; `name:line` jumps to a line |
| `s` | Search the text of the project (ripgrep when installed); `alt+r` or `F2` for a pattern, `alt+w` or `F3` for whole words |
| `o` | Outline: the definitions of the open file |
| `t` | Find a definition anywhere in the project |
| `d` | Go to the definition of the name under the cursor, the nearest first; `[` comes back |
| `u` | Find where the name under the cursor is used, as text, without the lines that define it; `Enter` jumps there and `[` comes back; see [Usages](#usages) |
| `/` | Find in the file; `n` and `N` step through the matches |
| `:` | Go to a line |
| `[` `]` | Back and forward through the files you have visited |
| `l` | Commit log; the diff of each commit beside it, `/` filters by message, `Enter` on a diff line opens it |
| `L` | History of the open file, following renames |
| `B` | Branches, compared with the default branch: `Enter` the log of the commits only on the branch, then those it merged into the default branch marked `✓`, where `h` adds those only on the default branch and the history they share, `d` the diff, `v` browse the files read-only without switching branch; the first row returns to the working tree |
| `g` | All uncommitted changes, staged or not, and new files, as one diff |
| `b` | Show who last changed each line; `Enter` on a line opens that commit |
| `c` | Show or hide what the tests ran, from the [[Coverage]] reports |
| `G` | [[Dependencies]] graph: the packages of one level as layered boxes, what depends on what above what it depends on, with a count on each line; arrow keys or `Tab` select, `Enter` goes into a box, `Backspace` out of it, `/` finds, `c` finds cycles, `i` shows what depends on a box and then what it depends on, `o` opens the code |
| `a` | [[Asking Claude]] to describe the directory, package, file or class; only when `claude` is installed and logged in |
| `e` | Edit in `$VISUAL` or `$EDITOR` at the cursor line |
| `p` | Copy `path:line` to the clipboard |
| `i` | Project overview |
| `\` | Show or hide the file tree |
| `>` `<` | Widen or narrow the file tree; dragging the line beside it with the mouse resizes it too, and the width is remembered |
| `.` | Show or hide files that git ignores |
| `R` | Read the file list again |
| `S` | Enter the selected submodule, or the one of the open file, as a project of its own; `S` again goes back out |
| `r` | Rendered or source view of a Markdown file |
| `Tab` | Switch between the tree and the code |
| `?` | The key reference |
| `q` | Quit |
| `↑` `↓` `j` `k`, `←` `→` | Move by line and by character |
| `Home` `End` | Start or end of the line |
| `PgUp` `PgDn` `Space`, `ctrl+u` `ctrl+d` | Move by page or half a page |
| `ctrl+Home` `ctrl+End` | Start or end of the file |
| `Enter` | Open the file in the tree; `←` and `→` close and open directories |
| `ctrl+p` | Command palette, where the color theme can be changed |

The mouse works too: click to place the cursor, scroll to move.

## Definitions

Outline and go-to-definition know the definitions of Python, Java, Kotlin, Go, Rust, JavaScript, TypeScript, C, C++,
Bash and Markdown headings.

## Usages

![The usages of a function: the lines that call it, with the file and line of each and a preview](https://raw.githubusercontent.com/adeptum-labs/spyc/master/docs/usages.svg)

`d` goes to a definition; `u` goes the other way and lists where the name under the cursor is used. It is a text
search over the files of the project for the whole word, in the list of the search with a preview of each hit, and the
lines that define the name are left out, in this file and in the others. `Enter` opens a hit at its line, `[` comes
back, and `Esc` closes the list. `F2` turns the search into a pattern and `F3` turns whole words off, as in `s`.

The search reads text, not the structure of the code, so a name in a comment or a string is a hit too, and so is
another function that has the same name. In a branch view the list reads the files of the branch.

## Git

![The commit log with the diff of a commit](https://raw.githubusercontent.com/adeptum-labs/spyc/master/docs/log.svg)

In a git repository the tree marks changed files and their directories, the code view marks added, changed and
deleted lines in the margin, and the overview and the title tell the branch, the number of changes and the last
commit. In a branch view the tree, the code, the search, the outline and the graph read from the branch, the log
lists the commits only on the branch and those it merged as from `B`, and editing, coverage and the changes of the
working tree are off.
