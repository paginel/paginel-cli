# 07 — A Markdown report in a format file (`.pformat`)

Two files and the binary are all it takes: a Markdown report, and a **format**, `larchwood.pformat`, that
holds everything about how the report looks (cover, logo, fonts, colours, numbered headings, captions,
header and footer). No Word template, no LaTeX, no data file.

```sh
cd examples/07-format-file
mkdir -p out
paginel-text convert report.md out/report.pdf
```

![Page 1 of out/report.pdf](out/report.png)

The result: [out/report.pdf](out/report.pdf), four pages: the cover, the contents, the report, the next
steps.

## What is in the folder

| File | What it is |
|---|---|
| `report.md` | the text, in Markdown; its front matter names the format (`style: larchwood.pformat`) and gives the cover's fields |
| `larchwood.pformat` | the format: one file, its settings (JSON, compressed) and the logo it uses |
| `images/chart.png` | the figure of the report |
| `format/` | the format's sources, to change it: `larchwood.style.json` and `logo.png` (not needed to make the PDF) |

## The report

```markdown
---
title: "Quarterly review"
subtitle: "Shop opening hours and visits, 2026"
style: larchwood.pformat
author: "Alex Martin; Sam Rivera"
client: "Example Bakery Ltd"
date: "30 November 2026"
---

# Summary {-}

<!-- style: lead -->
Visits grew every quarter in 2026, …

> [!summary]
> Keep the new opening hours, and open on Sunday mornings from March (section [-@sec:next]).

# Visits {#sec:visits}

Average visits a day, per quarter, are in [@fig:visits]; the opening hours … are in [@tbl:hours].

![Average visits a day, per quarter](images/chart.png){#fig:visits}

Table: Opening hours and visits {#tbl:hours}

| Quarter | Opening hours | Visits a day |
|---|---|---:|
…
```

## What to look at

- **The cover** comes from the format: the logo, `title`, `subtitle`, and two columns with `client`,
  the authors and `date`. The fields are the front matter's: any key you add (`client`, `project`…)
  can be used by the format as `{client}`, `{project}`.
- **The contents** (table of contents) follows the cover, with page numbers: the format says so
  (`"cover": {"then": "toc"}`).
- **Numbered headings**: `1 Visits`, `1.1 What changed`. `# Summary {-}` is left out of the numbering.
- **Cross-references**: `[@fig:visits]` becomes “figure 1”, `[@tbl:hours]` “table 1”,
  `[-@sec:next]` the number alone (“2”), `[@fig:visits page]` the page the figure is on.
- **Captions**: the figure's text becomes “Figure 1. Average visits a day, per quarter”, below it; the
  table's `Table:` line becomes “Table 1. Opening hours and visits”, above it.
- **Boxes**: `> [!summary]` and `> [!note]` are drawn as the format describes them (title, colour,
  bar).
- **A paragraph style**: `<!-- style: lead -->` before a paragraph gives it the format's `lead` style.
- **Header and footer**: the firm's name and the client at the top, the title and `{PAGE} / {PAGES}` at
  the bottom; none on the cover (`"first": {"header": null, "footer": null}`).

## Change the format

The format is made from `format/larchwood.style.json` and the files it names (here `logo.png`):

```sh
paginel-text style check format/larchwood.style.json             # reads it, says what is wrong
paginel-text style pack format/larchwood.style.json larchwood.pformat
paginel-text style specimen larchwood.pformat out/specimen.pdf   # every part of the format, on a few pages
paginel-text style unpack larchwood.pformat unpacked              # back to a folder: the JSON and the logo
```

Try `"accent": "#1f4e79"` in `colors`, or `"numbers": ["{1}."]` in `headings`, pack again, and convert
again. Every key is in [Formats](../../docs/formats.md) and in the JSON Schema that
`paginel-text style schema` prints.

## Other outputs

```sh
paginel-text convert report.md out/report.docx     # Word: the formatting written as it is (see below)
paginel-text convert report.md out/other.pdf --style livrable  # a built-in format instead (paginel-text style list)
paginel-text convert report.md out/report.pdf --pdfa            # PDF/A
```

A `.docx` made from a format is **flattened**: the numbers, the contents and the captions are written
as text, the boxes as tables, and the command says so. The PDF is the reference.

Fill a Markdown template that names a format the same way, with data: `paginel-text fill template.md
data.json out/report.pdf` lays the result out with its `style:` (see [Formats](../../docs/formats.md#fill-a-template-with-a-format)).

The fonts are those built into `paginel-text` (Carlito, Liberation); a format can bring its own (see
[Formats](../../docs/formats.md#fonts)). All names in this example are invented.
