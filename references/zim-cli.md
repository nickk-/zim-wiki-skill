# The zim CLI

Reference for the Zim Desktop Wiki command line interface. Read this when a task actually
needs the CLI (export, import, conversion, index). For everyday work the rules in
`SKILL.md` are sufficient.

Zim ships a command line interface. Use it for file-producing operations — `--export` freely,
`--import` and `--convert-notebook` only after permission (see the rules at the end). Do **not**
use it for searching or for reading information back — see the stdout limitation below.

## Binary

Find it via `PATH` (`where zim` on Windows, `command -v zim` elsewhere), then known install
locations, then ask the user. If a `profile.md` exists next to `SKILL.md`, it has the exact
path for this machine. Call it with the full path, quoted. Zim's own manual is shipped with
the installation (man page and a `manual/Help/` notebook).

## Subcommands

```
zim [OPTIONS] [NOTEBOOK [PAGE_LINK]]
zim --gui      [OPTIONS] [NOTEBOOK [PAGE_LINK]]
zim --server   [OPTIONS] [NOTEBOOK]
zim --export   [OPTIONS] NOTEBOOK [PAGE]
zim --import   [OPTIONS] NOTEBOOK PAGE FILES
zim --search   [OPTIONS] NOTEBOOK QUERY
zim --index    [OPTIONS] NOTEBOOK
zim --convert-notebook [OPTIONS] NOTEBOOK
zim --plugin   PLUGIN [ARGUMENTS]
zim --manual
```

Export options: `-o/--output` (mandatory), `--format` (default `html`), `--template`,
`-r/--recursive`, `-s/--singlefile`, `-O/--overwrite`, `--root-url`, `--index-page`.
Search options: `-s/--scores`, `-w/--whole-word`, `-c/--match-case`, `--sorted`.
Index options: `-f/--flush`.

## Critical limitation: stdout may be discarded

Some builds (notably the Windows GUI-subsystem executable) attach no console; anything written
to stdout/stderr is silently dropped.

Consequences:

- `--help`, `--version`, `--verbose`, `--debug` produce **no output at all**. This is not an
  error and not a broken installation.
- `--search` returns **no results to the terminal**. It is useless as a search interface. Do
  not try to salvage it via exit codes: in a pipeline, the exit code belongs to the last
  command of the pipe, not to zim.
- Never conclude "the command failed" from empty output. Judge success by **filesystem
  effects** (files created, timestamps) and, where no pipe is involved, by the exit code.

**For searching, always use `grep`/`rg` over the `.txt` files instead of `--search`.**

## Verified working

`--export` writes real files and is the reliable way to use the CLI: on a test notebook,
`--export --format=html -o <temp dir>` produced a full HTML site. Judge such commands by the
files they create, not by terminal output.

Opening a page in the running instance: `zim <notebook> "<Page Name>"` switched the running Zim
to that page, showed an externally created file, and re-read an externally changed file, also
when that page was already open (buffer unmodified). The file on disk was left untouched.
Not tested: the same call while the open page has unsaved changes in Zim.

## Rules for using the CLI

1. **Ask before running any CLI command that writes into a notebook** (`--index`, `--import`,
   `--convert-notebook`, `--plugin`). Same permission rule as for file edits. `--index` writes
   `<notebook>/.zim/index.db` and `state.conf`, so it is a write operation.
2. **`--export` into a temp directory needs no permission.** Never set `-o` to a notebook path.
3. **Never run `--convert-notebook`** without explicit permission *and* a backup — the manual
   itself marks it `!!!EXPERIMENTAL MAKE A BACKUP FIRST!!!`. It rewrites every page.
4. **The plain call is a reload signal, not a way to read back.** `zim <notebook> "<Page Name>"`
   with no subcommand hands the page to the running instance, which opens it from disk; the
   command returns within seconds. Use it after editing pages so the user sees the change, and
   say that you are doing so, because it switches the page the user is looking at. With no
   instance running it starts the GUI and blocks, so run it with a timeout. Never add
   `--non-unique`. The call saves an open page first if it has unsaved changes, which can
   overwrite your edit; this case was not tested.
5. **Do not use `--server`** unless explicitly asked; it opens a network port.
6. Zim's HTML export is **not** a searchable offline site (no full-text index). Do not offer it
   as a substitute for a real static-site build.
7. Allow generous timeouts for export on large notebooks, then verify the output directory.
