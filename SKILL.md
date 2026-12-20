---
name: zim-notes
description: Work with Zim Desktop Wiki notebooks — create, find, edit, and organize wiki pages, journals, quotes. Use this skill whenever the user asks to create, find, edit, or organize Zim wiki content.
license: MIT
compatibility: Requires Zim Desktop Wiki installed (any OS). Reads/writes Zim notebooks (folders containing notebook.zim).
metadata:
  version: "1.1"
---

# Zim Desktop Wiki

Zim stores wiki pages as plain text files (`text/x-zim-wiki`) in notebook folders. This skill covers
creating, finding, editing, and organizing that content.

**If a file `profile.md` sits next to this `SKILL.md`, read it first** — it holds local
paths, notebook lists, and house conventions. Without it, discover everything yourself:
notebooks are folders containing `notebook.zim`; read their metadata from that file.

## Hard rules

1. **Never write, modify, or delete wiki content without explicit permission first.** Propose
   the change, wait for approval, then act. Reading is always allowed. Throwaway artefacts
   outside the notebooks (temp exports, build output) do not need permission.
2. **Wiki content is only written inside notebook directories** (folders containing
   `notebook.zim`). The single exception is a temporary output directory outside the notebooks
   for exports and build artefacts. Never point an export at a notebook path.
3. **Never modify `notebook.zim`** unless the user explicitly asks. Reading it is expected.
4. **Preserve encoding and line endings per file.** UTF-8 without BOM; line endings vary —
   detect the existing style of the specific file before writing (see "Writing files safely").
5. **Do not reformat or reflow existing content** — edit only what was asked for, including not
   "normalising" line endings in existing files.
6. **Zim does not reload a page on its own, and you cannot see which page is open there.** Your
   edit is on disk at once; an open page shows it only after a reload. To trigger one, call
   `zim <notebook folder> "<Page Name>"` for each changed page, as a plain call without
   `--non-unique`: the running Zim instance then opens that page anew from disk, even if it is
   already open (tested, see `references/zim-cli.md`). What you still cannot see are unsaved
   changes in Zim. Zim saves them by itself a few seconds after the last keystroke, but a save
   that lands after your edit overwrites it. So name every page you intend to change when you
   ask for permission, and list the changed pages again afterwards. If the user lost an edit
   this way, re-apply yours once Zim has saved. After creating a page, check that its file name
   is exactly the mapped one (spaces become underscores): under a wrong name Zim treats the
   page as not yet created and shows an empty template. Zim finds a page created externally as
   soon as it is opened; the side pane lists it only after //Tools → Check and Update Index//.
   A page whose file was removed externally stays listed there until the user clicks it; Zim
   then drops it from the index by itself.

## Notebooks

A notebook is a folder containing `notebook.zim`. Authoritative metadata lives there:
`name`, `interwiki`, `home`, `endofline`, `notebook_layout`, `default_file_extension`.
Read it when in doubt; never edit it. Notebooks without an interwiki alias cannot be linked
from other notebooks.

## Markup conventions

Zim wiki format (`text/x-zim-wiki`), NOT Markdown. **Markdown notebooks are not covered by
this skill**: Zim's Markdown support is experimental (see its `Markdown_Syntax` manual page),
and this skill is written for wiki-format notebooks only. If a notebook uses Markdown
(`default_file_format=markdown` in its `notebook.zim`), say so and do not apply these rules.

Wiki syntax:

- **Headings**: `====== H1 ======`, `===== H2 =====`, `==== H3 ====`, `=== H4 ===` (equals on
  both sides). The page title is **six** equals; five is a section.
- **Emphasis**: `**bold**`, `//italic//`, `__underline__`, `~~strikethrough~~`
- **Links**: `[[target]]`, `[[target|label]]`, `[[+subpage]]` (below current),
  `[[Namespace:Page]]`, interwiki `[[alias?Page]]`
- **Images** (inline): `{{./image.png}}` — embeds the image. Match the path style of the file
  you are editing.
- **File attachments** (non-image files): `[[./file.pdf]]` — a link, **not** `{{…}}`.
  `{{…}}` on a PDF produces a broken image.
- **Lists**: `* item`, sub-items indented with two spaces; checkboxes `[ ]` / `[*]` / `[x]`
- **Tags**: inline `@tag`
- **Verbatim**: `'''` on its own lines, or backticks inline
- **Page header**: every page starts with metadata lines, then a blank line:
  ```
  Content-Type: text/x-zim-wiki
  Wiki-Format: zim 0.6
  Creation-Date: <ISO 8601 with offset>
  ```
  Copy the header from a sibling page. The header is metadata, not content.
- **First heading** repeats the page title: `====== Page Name ======`.

## Creating a new page

Do not invent the page skeleton. Copy it from a sibling page and adapt.

### Step 0 — choose the file name

Zim maps a page name to a file name. Get this wrong and the page exists on disk but is
unreachable from Zim.

- **Spaces become underscores**: page `My Topic` → `My_Topic.txt`.
- **Extension** from `default_file_extension` (usually `.txt`).
- **Subpages live in a folder named after the parent page** (`notebook_layout=files`):
  page `Topic` is `Topic.txt`, its subpage `Sub` is `Topic/Sub.txt`.
- **`:` separates hierarchy levels**: `[[Topic:Sub:Page]]` → `Topic/Sub/Page.txt`. A
  **leading** `:` forces resolution from the notebook top level; without it, links resolve
  relative to the current page.
- **Forbidden characters in page names** (per the Zim manual): `?` `#` `/` `\` `*` `"` `<` `>`
  `|` `%`. `:` is allowed — it is the hierarchy separator. Avoid a leading `+` in names (it is
  a relative-link prefix).

### Step 1 — get the current date, never guess it

Run `date` (or equivalent) first. For `Creation-Date` use ISO 8601 with the local UTC offset.
Any further date line (some users keep an "Angelegt …" line) follows the notebook's existing
convention — copy the format from a sibling page, including language and padding. See
`profile.md` if present.

### Step 2 — write the file with the skeleton

```
Content-Type: text/x-zim-wiki
Wiki-Format: zim 0.6
Creation-Date: <ISO 8601 with offset>
<blank line>
====== <Page Name> ======
<optional date line, per notebook convention>
```

Rules that are easy to get wrong:

- Encoding **UTF-8 without BOM**; line endings per file (detect, see below). Default for a new
  file is the notebook's `endofline` (`dos` → CRLF, `unix` → LF). Write bytes explicitly.
- The file ends with **a single line break in the detected style** — no extra blank line.
- File name follows Step 0.

### Step 3 — verify before reporting

Inspect the written file byte-wise (e.g. `od -c | head`, or `cat -A` in a bash shell —
`^M$` means CRLF, `$` means LF). Confirm: header lines, blank line, title heading, no BOM, and
the intended line endings.

### Step 4 — link the new page

A page nobody links to is invisible in practice. Two cases:

**a) Subpage of an existing hub page** — add a section to the hub:

```
===== <Page Name> =====
[[+<Page Name>]]
```

Append at the end of the hub page unless it has an obvious topical ordering. `<Page Name>` is
the **page name with spaces**, not the file name with underscores.

**b) Top-level page** — link it from the notebook's **home page** (the `home=` value from
`notebook.zim`, converted to a file name per Step 0). If the home page has a section for new
entries (often called "Landing Zone" or "Sort Out"), append there; otherwise append at the
end and tell the user where you put it. Do not invent a new section.

## Showing content to the user

Notebook pages can hold secrets such as API keys, passwords or tokens, and capture pages collect
them unchecked. When you print, quote or list notebook content (whole files, line ranges, search
hits), mask token-like strings before they reach the transcript: long key fragments, with or
without a provider prefix, and values in `key = value` lines. Report the find to the user
separately and never copy a secret into another note.

## Journal pages

Journals live in a `Journal/` folder; the layout differs per notebook. Always list that
folder first and copy the pattern you find — do not invent one, and do not create a `Journal`
folder in a notebook that has none without asking. A page `Journal.txt` next to the folder is
the journal's description or index, not the journal itself — do not write entries into it.

## Source of truth

When sources disagree, the higher one wins — and this skill should be corrected afterwards:

1. The notebook's own `notebook.zim`.
2. The existing file you are editing (line endings, image path style, heading level, date
   format). Copy its style rather than trusting a rule of thumb.
3. The bundled Zim documentation shipped with the installation (man page, `manual/Help/`).
4. `profile.md` (local conventions and paths).
5. This skill.

## Notebook hierarchy

A notebook is a tree of pages; the tree is the folder structure on disk:

- **A folder holds both subpages and attachments.** Page `Topic` is `Topic.txt`; its
  attachments live in `Topic/` (e.g. `Topic/image.png`), and so do its subpages. Never "tidy
  up" a page folder — you would delete attachments.
- **A parent page file is optional.** `Journal/2023/07.txt` can exist without `Journal.txt` or
  `2023.txt`; Zim still shows the parents. Do not create placeholder parent pages.
- **Links resolve relative to the current page**, same section first, then parents bottom-up.
  Prefixes: leading `:` = from notebook top level, `+` = subpage of current page, `#` = anchor
  within the page, `?` = interwiki, `/` = external file. Use `:` or `+` when the intent must
  be unambiguous.
- **A folder is not a page.** Before you propose `<Folder>/<Name>` as a destination (for example
  when sorting a capture page), check for `<Name>.txt` separately: a folder of that name may hold only
  attachments or subpages, or nothing at all. If the page does not exist, say so and propose
  creating and linking it (see "Creating a new page") instead of naming an empty folder as the
  target.
- **Links to pages that do not exist yet are valid.** Zim creates the page on click. A
  "dangling" link is an intention, not a defect — never delete or "repair" it.
- **Never rename, move or delete pages on disk.** Zim's "Delete Page" moves the page plus all
  subpages and attachments to the trash; renaming in the GUI rewrites links. At file level
  both leave dangling links. Do it in the GUI, or with explicit permission and link fixes.
- **`.zim/` is the index folder** (`index.db`, `state.conf`). Never edit it by hand.

## Writing files safely

Text editors and naive write helpers normalise line endings to LF, which silently rewrites a
CRLF file. Procedure for every write to a notebook file:

1. Detect the existing style by counting bytes, e.g.
   `python -c "b=open(r'PATH','rb').read(); print(b.count(b'\r\n'), b.count(b'\n')-b.count(b'\r\n'))"`
   (CRLF lines, LF-only lines). Do not infer line endings from `sed`, `grep` or `cat -A` in a shell:
   in MSYS / Git Bash on Windows, `sed` strips `\r`, so a CRLF file looks like LF. For a new file, use
   the notebook's `endofline` (`dos` → CRLF, `unix` → LF).
2. Write **bytes**, not text, with the detected ending, UTF-8 without BOM:

```python
content = "====== Title ======\r\nSome content\r\n"
open(path, "wb").write(content.encode("utf-8"))
```

3. Verify afterwards (Step 3).

For small in-place edits, prefer a byte-level replace (read bytes, replace a unique byte
sequence, write bytes) over rewriting the whole file.

## The zim CLI

Zim ships a CLI, but its stdout may be discarded depending on the build — use it only for
file-producing operations. **Read `references/zim-cli.md` before using it** (subcommands,
limitations, usage rules).

The one rule needed without reading it: **never use `--search`**; search with `grep`/`rg`
over the `.txt` files.

## Conventions

- New pages go in the notebook whose topic fits; when unsure, ask.
- Keep the existing namespace/folder structure of the notebook.
- Cross-notebook links use interwiki syntax: `[[alias?Page]]`.
- Search with `grep`/`rg` over the `.txt` files, never `zim --search`. Only `.txt` files under
  notebook roots are wiki pages — other files in the tree are not.
