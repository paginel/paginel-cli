# 07 — A Markdown report laid out by a format (`.pformat`)

You write the report in Markdown. A **format**, one `.pformat` file, decides how it looks: the cover and
its logo, the table of contents, fonts and colours, numbered headings and captions, boxes, the header
and the footer. `paginel-text` puts the two together into a PDF. No Word template, no LaTeX, no data
file.

```sh
cd examples/07-format-file
mkdir -p out                                   # paginel-text does not create folders
paginel-text convert report.md out/report.pdf
```

The command prints nothing when all went well. The result, [out/report.pdf](out/report.pdf), has four
pages: the cover, the contents, the report, the next steps.

![The four pages of out/report.pdf, laid out by larchwood.pformat](../../media/format-larchwood.png)

## The same text, another format

The folder holds a second format, `harbour.pformat`. Give it with `--style`, which wins over the
format named in the Markdown:

```sh
paginel-text convert report.md out/report-harbour.pdf --style harbour.pformat
```

![The four pages of out/report-harbour.pdf, laid out by harbour.pformat](../../media/format-harbour.png)

Not a word of `report.md` changed: a navy cover, serif text, “1.” headings, “Fig. 1 — …” captions below,
“fig. 1” in the text, “Page 2 of 4” in the footer. Both firms are invented.

## What is in the folder

| File | What it is | Needed to make the PDF? |
|---|---|---|
| `report.md` | the text, in Markdown; its front matter names the format (`style: larchwood.pformat`) and gives the cover's fields | yes |
| `images/chart.png` | the figure of the report, named in `report.md` | yes |
| `larchwood.pformat` | the format named in `report.md`: one file holding its settings (JSON, compressed) and its logo | yes |
| `harbour.pformat` | a second format, to try with `--style` | no |
| `format/` | the formats' sources, to change them: `larchwood.style.json` and `logo.png`, `harbour.style.json` and `harbour-cover.png` | no |

## The report

The front matter (between the `---` lines) names the format and gives the **fields** that the format
places on the cover, in the header and in the footer. The body is ordinary Markdown with a few
notations that the format gives a look to:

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

## What to look at in the PDF

| In `report.md` | In `out/report.pdf` (Larchwood) |
|---|---|
| the front matter: `title`, `subtitle`, `client`, `author`, `date` | **the cover**: the logo, the title and subtitle, “Prepared for” the client, “Prepared by” the authors and the date |
| nothing: the format says `"cover": {"then": "toc"}` | **the contents** after the cover, with page numbers |
| `# Visits {#sec:visits}`, `## What changed` | **numbered headings**: “1 Visits”, “1.1 What changed” |
| `# Summary {-}` | a heading **left out** of the numbering |
| `![…](images/chart.png){#fig:visits}` | **a numbered caption** below the figure: “Figure 1. Average visits a day, per quarter” |
| `Table: Opening hours and visits {#tbl:hours}` | **a numbered caption** above the table: “Table 1. Opening hours and visits” |
| `[@fig:visits]`, `[@tbl:hours]` | **cross-references**: “figure 1”, “table 1” |
| `[-@sec:next]`, `[@fig:visits page]` | the number alone, “2”; the page the figure is on, “3” |
| `> [!summary]`, `> [!note]` | **boxes**, drawn as the format describes them: “In short”, “Note” |
| `<!-- style: lead -->` before a paragraph | that paragraph in the format's `lead` style (larger, italic, grey) |
| nothing: the format's `page` | **the header and footer**: the firm and the client at the top, the title and “2 / 4” at the bottom; none on the cover |

The numbers are worked out by `paginel-text`: add a figure before this one and every “figure 1” becomes
“figure 2”.

## Change the format

A format is made from a style sheet (`format/larchwood.style.json`) and the files it names (here
`logo.png`). Change the sheet, check it, pack it again:

```sh
paginel-text style check format/larchwood.style.json             # reads it and its files, says what is wrong
paginel-text style pack format/larchwood.style.json larchwood.pformat
paginel-text convert report.md out/report.pdf                    # the report, in the new format
```

Try `"accent": "#1f4e79"` in `colors`, or `"numbers": ["{1}."]` in `headings`. The same sheet and files
always pack into the same bytes, so a `.pformat` is easy to keep in git.

Two more commands help while you work on a format:

```sh
paginel-text style specimen larchwood.pformat out/specimen.pdf   # a few pages that show every part of the format
paginel-text style unpack larchwood.pformat unpacked              # back to a folder: the sheet and the logo
```

Every key of the sheet is in [Formats](../../docs/formats.md), and in the JSON Schema that
`paginel-text style schema` prints.

## Other outputs

```sh
paginel-text convert report.md out/report.docx     # Word, flattened (see below)
paginel-text convert report.md out/report.pdf --pdfa            # PDF/A
```

A `.docx` made from a format is **flattened**: the numbers, the contents and the captions are written
as text, the boxes as tables, and the command says so. The PDF is the reference.

A Markdown *template* with `{{placeholders}}` can name a format too: `paginel-text fill template.md
data.json out/report.pdf` lays the filled result out with its `style:` (see
[Formats](../../docs/formats.md#fill-a-template-with-a-format)).

The fonts are those built into `paginel-text` (Carlito, Liberation); a format can bring its own (see
[Formats](../../docs/formats.md#fonts)). All names and figures in this example are invented.
