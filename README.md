# zim-wiki-skill

[![skills.sh](https://skills.sh/b/nickk-/zim-wiki-skill)](https://skills.sh/nickk-/zim-wiki-skill)

A skill for Zim - A Desktop Wiki.

Lets an agent create, find, edit, and organize pages in Zim Desktop Wiki notebooks.

## Scope

Wiki-format notebooks (`text/x-zim-wiki`) only. Zim's Markdown support is experimental and
is **not covered** — see the note in `SKILL.md`.

## Design goals

- **Read-only by default.** The skill may browse notebooks freely; every write needs
  explicit permission. Zim pages are the user's real notes, not a scratchpad.
- **Discovery over hardcoded paths.** Notebooks, binaries and conventions are found via
  `notebook.zim`, `PATH`, known install locations or by asking — never assumed.
- **Publishable core, local profile.** `SKILL.md` + `references/` contain no personal data
  and pass the linter; everything machine- or user-specific lives in `profile.md`, which is
  gitignored.
- **Byte-safe writing.** Line endings and encoding are detected per file and written as
  bytes; editors that normalise to LF silently corrupt CRLF notebooks.
- **Wiki format only.** Zim's Markdown support is experimental and deliberately out of scope.
- **CLI where it is safe.** The zim CLI is used for file-producing operations only; its stdout
  may be discarded depending on the build, so search goes through `grep`/`rg`.

## Layout

| File | Publishable? |
|---|---|
| `SKILL.md` | yes — generic Zim behavior, procedures, hierarchy, safety rules |
| `references/zim-cli.md` | yes — CLI subcommands, stdout limitation, usage rules |
| `profile.md` | **no** — local notebooks, paths, date formats, house conventions (gitignored) |

`SKILL.md` reads `profile.md` first when present and falls back to discovery otherwise.

## Before publishing

```bash
cd ..            # src/skills
python lint_skills.py zim-notes/SKILL.md zim-notes/README.md zim-notes/references/zim-cli.md
```

Must report 0 findings. `profile.md` is intentionally not linted — it holds the local data
the linter is designed to catch.

## Install

```bash
npx skills add <owner>/zim-wiki-skill --skill zim-notes
```

## Feedback

Feedback is welcome — please open an **issue** in this repository, or contact the author
directly. Pull requests are disabled on purpose: issues are easier to review than diffs.

## License

MIT.
