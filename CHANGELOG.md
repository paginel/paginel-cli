# Changelog

All notable changes to `paginel-text`. Its version number follows the
[Paginel Text app](https://github.com/paginel/paginel-text)'s: both are built from the same engine.

## 0.4.3 — 2026-12-01

- **`paginel-text serve`** ([reference](docs/cli-reference.md#serve)): the PDF of a document on a web
  page of your computer (`http://127.0.0.1:8765/`), made in memory; `serve report.md report.pdf` also
  writes each PDF made to `report.pdf`.
  `--watch`: each save of the Markdown, a picture, the format or the bibliography makes the PDF again;
  the page keeps the page you were reading, or goes to the page that changed (`page 4 changed`).
  `--edit-format`: the document's `.pformat` opened in a folder beside it, so its sheet can be edited
  live ([Edit a format live](docs/formats.md#edit-a-format-live)). Local only by default (`127.0.0.1`).
- **Smaller PDFs** ([docs/convert.md](docs/convert.md#smaller-pdfs-the-pictures)): a picture with far more
  pixels than its size on the page needs is reduced to 300 ppi by default (a JPEG stays a JPEG, a PNG a
  PNG). `--images print|ebook|screen|original|<ppi>` and `--jpeg-quality N` choose, for `convert`, `fill`
  and `serve`; `--images original` keeps the pictures as they are, as before.

## 0.4.2 — 2026-11-30

- **macOS** (Apple silicon): an archive for macOS, added to this release on 2026-11-30; the install
  script (`install.sh`) installs it.

- **Formats** ([docs/formats.md](docs/formats.md), [examples/07-format-file](examples/07-format-file/)):
  a Markdown document laid out by a **format file**, `.pformat`, the same formats as the Paginel app:
  cover and logo, table of contents, numbered headings, numbered captions, cross-references
  (`[@fig:x]`, `[-@sec:y]`, `[@fig:x page]`), boxes (`> [!note]`), table styles, figure variants,
  headers and footers with the document's fields, fonts of its own.
  - `paginel-text convert report.md report.pdf`: the format the front matter names (`style:
    house.pformat`, relative to the Markdown's folder), or `--style FILE|NAME`. Also a `*.style.json`
    sheet with its files beside it, and three built-in formats (`rapport`, `livrable`, `note`).
    A `.docx` written from a format is flattened (numbers, contents, captions as text), and says so.
  - `paginel-text fill template.md data.json out.pdf`: a Markdown template is laid out by its
    `style:` too; `--style` gives another (Markdown templates only: exit 2 with a Word template).
  - `paginel-text style check | schema | specimen | list | pack | unpack`: read a format and say what
    is wrong, print the JSON Schema of a sheet, show every part of a format, list the built-in ones,
    pack a sheet and its pictures and fonts into one `.pformat` (always the same bytes for the same
    files), unpack it into a folder.
  - What a format could not do is said on standard error (an unknown box, a label that does not
    exist, a picture missing); the exit code stays 0.
- **PDF input** (`convert x.pdf x.docx|x.md`): tables drawn with borders in a PDF without tags are
  read as tables (merged cells, a table continued on the next page joined, its repeated header row
  removed).
- Markdown front matter: a comment after a value (`# …`) is removed; `author:` as a YAML list (as Pandoc writes it) is read as `a; b`.

## 0.3.0 — 2026-11-15

First public release.

- **`paginel-text fill`**: fills a Word template (`.docx`, `.dotx`, `.docm`, `.dotm`) or a Markdown
  template (`.md`) with values from JSON (a file or standard input), `--set KEY=VALUE` or
  `--set KEY=@FILE.md`, and writes a `.docx`, a `.pdf` or a `.md`.
  - Tags: `{{key}}`, `{{a.b}}`, `{{.}}`, `{{&key}}` and `{{{key}}}` (plain text), sections
    `{{#key}}…{{/key}}` and inverted sections `{{^key}}…{{/key}}`, comments `{{! … }}`, with
    Mustache's context stack. Names may use any Unicode letter.
  - Values are Markdown: inline formatting in a sentence, in the placeholder's own font; headings,
    lists, quotes, code, tables, pictures, page breaks and footnotes when the placeholder is alone in
    its paragraph, with the template's styles.
  - Pictures from local files (PNG, JPEG, GIF, WebP, TIFF) or `data:` addresses, sized and placed by
    their title (`"width 5cm"`, `"width 50%"`, `"right; width 35%"`, `"behind; page 0 0"`…),
    confined to the data's folder unless `--allow-any-path`; never downloaded.
  - Sections repeat a piece of a paragraph, paragraphs and list items (numbering continues), or table
    rows (keeping the table's style); they nest.
  - Placeholders are found in the body, tables, headers and footers (first page, even pages, every
    section), footnotes, text boxes, content controls, and the text and addresses of hyperlinks, even
    when Word split them across several runs. Tags in endnotes, comments and field codes are
    reported, not filled.
  - Everything the fill does not change is copied byte for byte from the template.
  - `--strict`, `--keep-missing`, `--breaks`, `--json`, `--base`, `--allow-any-path`, `--pdfa`,
    `--lang`. Exit codes 0, 1, 2, 3.
  - Data files in UTF-8 (with or without a byte order mark) or in UTF-16 with a byte order mark, as
    Windows PowerShell 5.1 writes them with `>` and `Out-File`; the same for `--set KEY=@FILE`.
  - Messages that say what to do: an output folder that does not exist (`folder out does not exist
    (it is not created)`), an output without an extension, a read-only output (`read-only file, not
    replaced`), a folder that refuses writing, invalid JSON with its line and column, `1 value
    written` in the singular.
  - An existing output is replaced through a temporary file and keeps its permissions; a failure
    leaves it untouched.
- **`paginel-text fields`**: the placeholders a template expects, as a tree, as JSON, as a JSON
  Schema (`--schema`) or as a data skeleton (`--example`).
- **`paginel-text convert`**: Word, Markdown, text and PDF conversions; a Markdown file's local
  pictures are read relative to its folder.
- Messages in English and French: `--lang`, else `PAGINEL_LANG`, `LC_ALL`, `LC_MESSAGES` or `LANG`;
  on Windows without them, the Windows display language.
- Binaries for Linux x86_64 (glibc 2.35 or later) and Windows x64 (Windows 10 and 11, no Visual C++
  runtime needed). No macOS build in this version: it comes in a later one.
