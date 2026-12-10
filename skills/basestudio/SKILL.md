---
name: basestudio
description: Query and change Obsidian Bases (.base files) and BaseStudio databases (.basestudio files) through the BaseStudio app's MCP server or its basestudio command line. Use it to list a Base's views and properties, query a view with its filters, formulas and sorting, read a record, change one or many records, create, trash and restore records, and undo or redo changes in the history the app shares. Use it whenever a task reads or edits the records of an Obsidian Base or a BaseStudio database.
license: Proprietary. The skill text may be copied and installed freely; BaseStudio itself is commercial software.
compatibility: Needs the BaseStudio desktop app (macOS or Linux) from https://basestudio.dev, with its command line installed (BaseStudio → Install Command Line Tool…).
metadata:
  author: Gabriel Bacha
  homepage: https://basestudio.dev
---

# BaseStudio

BaseStudio is a database editor for Obsidian Bases. Its MCP server and its `basestudio` command line run the app's own
code, so they read a Base exactly as its table shows it, and they write records as the app does.

- A `.base` file in an Obsidian vault selects Markdown notes. Each note is a record: its YAML frontmatter holds the
  properties, and the Markdown after it is the note text.
- A `.basestudio` file is a database: one or more Bases (tables) and their records in one file. Choose a table with
  `table` (MCP) or `--table NAME` (command line). The default is the main table.

## Choose the way in

1. **MCP tools** (names such as `list_views`, `query`, `set_record`): use them when they are available.
2. **The command line**: run `basestudio --help`. It has the same operations and also changes the Base itself
   (`set-type`, `check --fix`, table management).
3. If neither is installed, tell the user to install BaseStudio from https://basestudio.dev and to select
   **BaseStudio → Install Command Line Tool…**. Then add the MCP server: `claude mcp add basestudio -- basestudio mcp`
   (Claude Code) or `codex mcp add basestudio -- basestudio mcp` (Codex).

Do not edit a record's frontmatter by hand when BaseStudio is available. Hand edits skip the value checks and the
revision check, and the user cannot undo them in the app.

## Work in this order

1. **Learn the Base.** Call `list_views` (`basestudio views`) and `get_schema` (`basestudio schema`). They give the
   views, the property ids, their types and the options of select properties.
2. **Read.** Call `query` (`basestudio query`) on a view. Narrow it with `where` (`key=value`, `key!=value`,
   `key~text`), `search` and `columns`. Page with `limit` and `offset`; the result gives `total` and `matched`.
3. **Read a record before you change it.** `get_record` (`basestudio get`) returns its properties, its note text and
   its `revision`.
4. **Change.** Pass the revision as `expect_revision` (`--expect-revision`). Then a note that the user or Obsidian
   changed after your read is refused, not overwritten.
5. **Check before large changes.** Run `bulk_set` with `dry_run: true` first (`--dry-run`), and show the user the
   planned changes before you apply them.
6. **Undo a mistake.** `history` lists the actions, and `undo` and `redo` reverse them. The user can also undo your
   change with the app's Undo.

## Records and values

Name a record by its vault path (`Projects/Launch.md`), a `[[link]]` or its note name.

Changes are strings, in one of four forms:

| Form        | Meaning                                                    | Examples                                                      |
| ----------- | ---------------------------------------------------------- | ------------------------------------------------------------- |
| `key=text`  | Read as the table reads typed text for the property's type | `status=Done`, `done=true`, `due=21/09/2026`, `link=[[Note]]` |
| `key:=json` | Store this JSON value as it is                             | `tags:=["a","b"]`, `rating:=null`, `due:="2026-09-21"`        |
| `key+=item` | Add an item to a list                                      | `tags+=web`                                                   |
| `key-=item` | Remove an item from a list                                 | `tags-=web`                                                   |

- Use the property key without `note.` (`status`, not `note.status`). File properties (`file.name`) and formulas
  cannot change.
- Dates in `key=text` form are DD/MM/YYYY. Use `key:="YYYY-MM-DD"` when you have an ISO date.
- A select property takes only its options. To use a new value, add it first with `add_option`
  (`basestudio add-option`).
- The note text is `body` (MCP) or `--body-file FILE` (command line; `-` reads standard input). It replaces the text
  after the properties.

## Examples

MCP:

```json
{ "tool": "query", "arguments": { "base": "/Users/me/Vault/Tasks.base", "view": "Open", "where": ["owner=me"] } }
{ "tool": "set_record", "arguments": { "base": "/Users/me/Vault/Tasks.base", "record": "[[Launch]]",
  "changes": ["status=Done", "tags+=shipped"], "expect_revision": "<revision from get_record>" } }
{ "tool": "create_record", "arguments": { "base": "/Users/me/Vault/Tasks.base", "view": "Open", "name": "Ship it",
  "changes": ["priority=High"], "body": "## Steps\n\n- Test\n" } }
```

Command line (JSON output by default; add `--format table` to show results to a person):

```bash
basestudio query  ~/Vault/Tasks.base --view Open --where status=Open --columns file.name,due
basestudio get    ~/Vault/Tasks.base "[[Launch]]"
basestudio set    ~/Vault/Tasks.base "Launch" status=Done --expect-revision <revision>
basestudio bulk-set ~/Vault/Tasks.base --view Open status=Done --dry-run
basestudio create ~/Vault/Tasks.base --name "Ship it" status=Open --body-file notes.md
basestudio undo   ~/Vault/Tasks.base
```

## Results and errors

- The results are JSON. A change returns each record's `status`: `saved`, `unchanged`, `conflict` or `failed`, with
  the new `revision` or the reason.
- A refused change is a tool error (exit status 1 on the command line) with a message that says why: a wrong value, a
  conflict, a read-only database, or the free version's limit. Fix the cause and try again. Do not work around a
  conflict by writing the file directly; read the record again instead.
- The free version edits Bases with up to a set number of records. If a change is refused for this reason, tell the
  user; reading and undo still work.
- While the BaseStudio app is open, each call runs in the app, so the user sees the change at once. Without the app,
  the call runs on its own with the same rules.
