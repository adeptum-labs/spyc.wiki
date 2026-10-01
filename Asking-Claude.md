# Asking Claude

`a` has Claude describe what is selected: in the tree the directory or file under the cursor, in the code a menu of the
class around the cursor, the file, and its package or directory, and in the dependency graph the selected box.
The answer is written into a screen of its own as Claude reads the code; `Escape` stops it and `r` asks again.

## When the key exists

The key exists only when spyc found `claude` on the path and `claude auth status` said it is logged in, which is checked
once at start without sending a request.

## What a question does

Each question starts `claude -p` in the root of the project with the tools `Read`, `Grep` and `Glob` only, so it cannot
run commands, change files or use the web, and with the settings files of the user and the project left out. The question
names what to describe and lists what spyc already knows of it: the files, the definitions, and what it depends on and
what depends on it in the [[Dependencies]] graph. It is answered by `sonnet` at low effort; `SPYC_CLAUDE_MODEL` names
another model. A question uses the quota of the Claude account.

## Cached answers

Answers are kept per project in `$XDG_CACHE_HOME/spyc`, by default `~/.cache/spyc`, and shown again at once. When the
files have changed since, the answer is shown with a note and `r` asks again. A question is stopped after five minutes.
