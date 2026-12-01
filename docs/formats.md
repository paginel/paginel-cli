# Formats: Markdown laid out by a `.pformat`

A **format** says how a document looks: paper and margins, fonts and colours, a cover, a table of
contents, numbered headings, numbered captions, boxes, table styles, figure sizes, the header and the
footer. You write the text in Markdown; the format does the rest. It is the same format as in the
Paginel app (*Format* mode), and the same engine.

A format is **one file**, `name.pformat`: its settings (a JSON “style sheet”, compressed) and the
pictures and fonts it uses, in a tar archive. You give it, keep it and replace it like a document. So
to make documents, you need the binary, a `.pformat`, and your Markdown:

```sh
paginel-text convert report.md report.pdf      # report.md says: style: house.pformat
```

The command prints nothing when all went well; what the format could not do is said on the standard
error output. The output folder must exist (`paginel-text` does not create folders).

**Try it** with [examples/07-format-file](../examples/07-format-file/): one report, two formats.

```sh
cd examples/07-format-file && mkdir -p out
paginel-text convert report.md out/report.pdf                                  # the format report.md names
paginel-text convert report.md out/report-harbour.pdf --style harbour.pformat  # another format, same text
```

| `larchwood.pformat` | `harbour.pformat` |
|---|---|
| ![The four pages laid out by larchwood.pformat](../media/format-larchwood.png) | ![The same four pages laid out by harbour.pformat](../media/format-harbour.png) |

## Use a format

Name it in the Markdown's front matter, with `style:`:

```markdown
---
title: "Quarterly review"
subtitle: "Shop opening hours and visits, 2026"
style: house.pformat
author: "Alex Martin; Sam Rivera"
client: "Example Bakery Ltd"
date: "30 November 2026"
---

# Visits

…
```

`style:` is read **relative to the Markdown file's folder**. It can be:

| `style:` | Read as |
|---|---|
| `house.pformat`, `formats/house.pformat` | a format file |
| `house.style.json` | a style sheet, with the pictures and fonts it names **in its own folder** (the unpacked form of a format) |
| `rapport`, `livrable`, `note` | a built-in format, by its name (`paginel-text style list`; the case does not matter) |

The built-in formats are written in French in version 0.4.2: their words (“Table des matières”,
“Tableau 1”, “En résumé”) and `style list` stay French whatever the document's `lang:` says. For a
document in another language, use a format file: start from the sheet of
[examples/07-format-file](../examples/07-format-file/format/larchwood.style.json).

Or give it on the command line, which wins over `style:`; the path is then relative to the current
folder:

```sh
paginel-text convert report.md report.pdf --style formats/house.pformat
paginel-text convert report.md report.pdf --style livrable
```

The front matter's other keys are the document's **fields**: the format uses them as `{title}`,
`{subtitle}`, `{client}`, `{date}`… on the cover, in the header and the footer. `author:` (several
names separated by `;`) is `{authors}`. Add any key you need (`project:`, `revision:`,
`confidential:`); a field the document does not have is left empty.

| Output | What you get |
|---|---|
| `.pdf` | the document laid out by the format: the reference. `--pdfa` for PDF/A |
| `.docx` | a Word file **flattened**: the numbers, the contents and the captions written as text, the boxes as tables; the command says so (`flattened Word…`) |
| `.md` | the Markdown, `style:` and the notations kept |

A format named in `style:` and not found is a warning: the document is converted without it (exit
code 0). One given with `--style` and not found is an error (exit code 1). What the format could not do
(an unknown box, a cross-reference to a label that does not exist, a picture missing) is said on the
standard error output.

## The Markdown a format reads

Paginel's Markdown ([Converting](convert.md#markdown-input)), plus a few notations that a format
gives a look to:

| Write | Get |
|---|---|
| `# Heading {#sec:intro}` | a numbered heading (if the format numbers them), with a label |
| `# Summary {-}` | a heading left out of the numbering |
| `![Caption](images/chart.png){#fig:chart}` | a figure with a numbered caption (“Figure 1. Caption”) |
| `![Caption](images/chart.png){#fig:chart .wide}` | the figure in the format's `wide` variant |
| `Table: Caption {#tbl:costs}` on the line before a table | a table with a numbered caption |
| `<!-- table: style compact -->` before a table | the format's `compact` table style |
| `[@fig:chart]`, `[@tbl:costs]`, `[@sec:intro]` | “figure 1”, “table 1”, “section 2” |
| `[-@sec:intro]` | the number alone: “2” |
| `[@fig:chart page]` | the page the figure is on |
| `> [!note]`, `> [!tip]`, `> [!warning]`, `> [!summary]`… | a box drawn as the format says (any name the format defines) |
| `<!-- style: lead -->` before a paragraph | the format's `lead` text style (any name the format defines) |
| `bibliography: refs.json` in the front matter, then `[@dupont2024]` | citations and a bibliography (CSL-JSON) |

To see all of a format at once:

```sh
paginel-text style specimen house.pformat specimen.pdf   # a document that shows each part of it
paginel-text style specimen house.pformat specimen.md    # the same in Markdown: a template to start from
```

## Fill a template with a format

A Markdown template with `{{placeholders}}` ([Template syntax](template-syntax.md)) can name a format
too. `fill` lays the filled document out with it, as `convert` does:

```sh
paginel-text fill template.md data.json out/report.pdf
paginel-text fill template.md data.json out/report.pdf --style house.pformat
```

```markdown
---
title: "Visit report"
style: house.pformat
client: "Example Bakery Ltd"
---

# Visits

{{#quarters}}
- **{{name}}**: {{visits}} a day
{{/quarters}}
```

The template's `style:` is read relative to the template's folder. `--style` works with a Markdown
template only: a Word template keeps its own styles (exit code 2). Placeholders in the front matter are
filled in `header:` and `footer:` only ([where](where-tags-work.md#a-markdown-templates-front-matter)):
the fields of the cover (`title:`, `client:`…) are not filled from the data yet, so write them in the
template, or make one template per value.

## Make a format

A format is made from a style sheet, `name.style.json`, and the files it names, in its folder:

```text
house/
  house.style.json
  logo.png
  fonts/Raleway-Regular.ttf
```

```sh
paginel-text style check house/house.style.json         # reads it and its files; its warnings
paginel-text style pack house/house.style.json house.pformat
paginel-text style unpack house.pformat house-unpacked  # back to a folder (made, or empty)
paginel-text style schema > style.schema.json           # the JSON Schema, for your editor or an agent
paginel-text style list                                  # the built-in formats
```

`pack` takes the sheet and the files its `assets` name, nothing else (a file named and missing is
said); the same sheet and files always give the same bytes. To start, copy the sheet of
[examples/07-format-file](../examples/07-format-file/format/larchwood.style.json).

### The sheet

```json
{
  "paginel-style": 1,
  "name": "House report",
  "lang": "en",
  "colors": { "accent": "#2f6b4f", "text": "#1f2a24", "grey": "#5f6368", "rule": "#c9d3cd" },
  "fonts": { "body": "Carlito", "mono": "Liberation Mono" },
  "assets": { "logo": "logo.png" },
  "page": {
    "paper": "A4",
    "margins": "2.8cm 2.4cm 2.4cm",
    "header": { "left": "House Ltd", "right": "{client}", "size": "8pt", "color": "grey", "rule": "0.5pt rule" },
    "footer": { "left": "{title}", "right": "{PAGE} / {PAGES}", "size": "8pt", "color": "grey" },
    "first": { "header": null, "footer": null }
  },
  "cover": {
    "blocks": [
      { "text": "![](logo \"inline; height 2cm\")" },
      { "text": "{title}", "style": "cover_title", "space_before": "5cm" },
      { "columns": ["**Prepared for**\n{client}", "**Prepared by**\n{authors}\n{date}"], "space_before": "6cm" }
    ],
    "then": "toc"
  },
  "text": {
    "normal": { "font": "body", "size": "11pt", "color": "text", "line": 1.15, "space_after": "6pt" },
    "heading1": { "size": "16pt", "bold": true, "color": "accent", "space_before": "18pt", "keep_with_next": true },
    "cover_title": { "label": "Cover title", "size": "32pt", "bold": true, "color": "accent" }
  },
  "headings": { "numbers": ["{1}", "{1}.{2}"], "suffix": "  " },
  "captions": { "figure": { "label": "Figure {n}", "separator": ". " }, "table": { "label": "Table {n}", "position": "above" } },
  "toc": { "title": "Contents", "depth": 2, "page_numbers": true }
}
```

| Key | What it holds |
|---|---|
| `paginel-style` | `1`, the version of the sheet |
| `name`, `description`, `lang` | its name, what it is for, the language of its words (“Figure”, “Contents”) |
| `colors` | named colours (`"accent": "#2f6b4f"`), usable wherever a colour is; `accent 10%` is a tint |
| `fonts` | font aliases: `"body": "Carlito"` |
| `assets` | the files, by name: pictures (PNG, JPEG, GIF, WebP, SVG) and fonts (TTF, OTF), as paths relative to the sheet |
| `page` | paper, orientation, margins, background picture, `header` and `footer` in three zones (`left`, `center`, `right`: text with fields and `{PAGE}`, `{PAGES}`), `first` for the first page (its own header, footer and background picture: a coloured cover, as in `harbour.style.json`) |
| `cover` | the cover's blocks (text, pictures by their asset name, two `columns`), then `"toc"` for the contents |
| `text` | text styles: `normal`, `title`, `heading1` to `heading6`, `caption`, `toc1` to `toc3`, `code`, `quote`, `footnote`, and your own (`lead`, `cover_title`…) |
| `headings` | the numbers of the headings: `["{1}", "{1}.{2}", "{1}.{2}.{3}"]` |
| `boxes` | boxes by name: label, fill, border, bar, title; `"hidden": true` keeps one out of the PDF |
| `tables` | table styles by name (`default`, and others): header row, borders, banding, padding, size, width |
| `figures` | figure variants by name (`default`, `wide`, `pair` for two pictures side by side…) |
| `captions` | the caption labels and where they go |
| `toc` | the contents: title, depth, dot leaders, page numbers |
| `references` | the words of cross-references and citations, the bibliography's title |

Every key, its values and units: `paginel-text style schema`. An unknown key is a warning, not an
error.

### Fonts

The built-in fonts are Carlito (metrics of Calibri), Liberation Sans, Serif and Mono (Arial, Times New
Roman, Courier New). To use another font, put its files in `assets` and name its family in `fonts`
(the family written in the font file):

```json
"fonts": { "body": "Raleway" },
"assets": { "raleway": "fonts/Raleway-Regular.ttf", "raleway_bold": "fonts/Raleway-Bold.ttf" }
```

The font is embedded in the PDF. A font file that no style uses is said (`… is named by no style`).
Check that the font's licence allows embedding.

## Edit a format live

`serve` shows the PDF on a web page of your computer and makes it again each time a file changes
([reference](cli-reference.md#serve)). With `--edit-format`, the format itself is opened for editing:

```sh
cd examples/07-format-file
paginel-text serve report.md --watch --edit-format
```

```text
http://127.0.0.1:8765/
report.md: PDF served at http://127.0.0.1:8765/; the current folder and its subfolders are watched (Ctrl+C to stop)
format opened in .larchwood.pformat.d/: change .larchwood.pformat.d/larchwood.style.json and its files, the PDF follows; the .pformat does not change until you make it again:
  paginel-text style pack .larchwood.pformat.d/larchwood.style.json larchwood.pformat
```

Open the address beside your editor, change a colour or a font size in
`.larchwood.pformat.d/larchwood.style.json`, save: the PDF follows, at the page you were reading. It is
also a good loop for an AI agent: it edits the JSON while you watch the result (`paginel-text style
check` says what is wrong with a sheet; `paginel-text style schema` gives it the rules). When the look is
right, pack the folder into the `.pformat` with the command printed above.

Pictures and fonts are files of that folder: replace one under the same name, or add one and name it in
the sheet's `assets`, and the PDF follows too. After each save, an agent reads
`http://127.0.0.1:8765/status`: once `version` has moved, `error` says why there is no new PDF (a JSON
cut in the middle: the last PDF stays), and `warnings` what the PDF could not do (a picture named and
missing, an unknown key). The page shows them too. The folder stays, so you can
stop and start again; delete it once the `.pformat` is made.

## Limits

- The header and footer zones hold text and fields, not pictures: put a logo on the cover, or in a page
  `background`.
- The built-in formats (`rapport`, `livrable`, `note`) are in French; a format file can be in any
  language (`lang` and the words of `toc`, `captions`, `boxes` and `references`).
- A `.docx` is flattened (numbers, contents and captions as text), until formats are translated to
  Word styles.
- A `.pformat` is 48 MiB at most, its files 40 MiB together, 20 MiB each, the sheet 1 MiB.
- A `.pformat` holds files, never links; names with `..` or absolute paths are refused.

See also [Converting](convert.md), [Command-line reference](cli-reference.md#style) and
[Limitations](limitations.md).
