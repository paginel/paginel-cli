<p align="center"><img src="icon.png" width="88" height="88" alt="Paginel"></p>

<h1 align="center">Paginel Text – CLI</h1>

<p align="center"><b>Fill Word templates with Markdown, or lay your Markdown out with a format, from the command line.</b><br>
Type <code>{{placeholders}}</code> in a .docx and fill it from JSON: get a .docx or a PDF.<br>
Or write Markdown and let one <code>.pformat</code> file make it a finished PDF: cover, contents, numbered headings, cross-references.</p>

<p align="center">
  <a href="https://github.com/paginel/paginel-cli/releases/latest"><img src="https://img.shields.io/github/v/release/paginel/paginel-cli?label=release&color=1f4e79" alt="Latest release"></a>
  <a href="#install"><img src="https://img.shields.io/badge/platforms-Linux%20%7C%20Windows%20%7C%20macOS-1f4e79" alt="Platforms: Linux, Windows and macOS"></a>
  <a href="#licence"><img src="https://img.shields.io/badge/licence-free%20%C2%B7%20proprietary-555555" alt="Licence: free, proprietary"></a>
  <a href="#privacy-works-offline"><img src="https://img.shields.io/badge/works-offline-2e7d32" alt="Works offline"></a>
</p>

<p align="center">
  <a href="#watch-the-film"><img src="media/paginel-text.gif" width="960" alt="paginel-text fills the {{placeholders}} of a Word invoice template from data.json: the template, the command and its report, then the filled invoice, a letter and a newsletter"></a><br>
  <sub>▶ <a href="#watch-the-film">Watch the 10-second film in full quality</a></sub>
</p>

**[Paginel](https://paginel.com)** is the word processor that complements Word and Google Docs, or
replaces them. Your `.docx` files stay `.docx` files; your AI agents write in them too. Made in France.
**Paginel Text – CLI** is its command-line version: the same engine as the app, in one command,
`paginel-text`, for your scripts, servers and agents. The desktop app (macOS, Windows, Linux) is
free and needs no account: [download it from GitHub](https://github.com/paginel/paginel-text/releases/latest).

It does two things.

**Fill a Word template.** Type `{{placeholders}}` in a Word document, keep your styles, headers, logos and table styles, and
let `paginel-text` fill them from JSON. Values are Markdown, so a value can be a word in a sentence,
a bold name, a link, a picture, a table, or a whole report with headings, lists and footnotes. The
result is a `.docx` that opens in Word as if you had typed it, or a PDF.

```sh
paginel-text fill template.docx data.json out.docx
```

**Lay your Markdown out with a format.** No Word at all: write in Markdown, and a format file
(`.pformat`) gives it a cover and a logo, a table of contents, fonts and colours, numbered headings and
captions, cross-references, boxes, headers and footers. Change the format, and the same text gets
another look.

```sh
paginel-text convert report.md report.pdf      # report.md's front matter says: style: house.pformat
```

One binary, no runtime, no account, and it works offline. Linux, Windows and macOS (Apple
silicon).

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="#quick-start-60-seconds"><b>Quick start</b></a> ·
  <a href="#how-it-works-markdown--a-format--pdf"><b>Formats</b></a> ·
  <a href="#examples">Examples</a> ·
  <a href="#privacy-works-offline">Privacy</a> ·
  <a href="#documentation">Documentation</a>
</p>

## How it works: fill a Word template

<table>
<tr>
<th>1 · A Word template</th>
<th>2 · Data, values in Markdown</th>
<th>3 · The filled document</th>
</tr>
<tr>
<td valign="top"><a href="examples/03-tables/"><img src="media/invoice-template.png" width="240" alt="Page 1 of the invoice template: {{invoice.number}}, {{client.name}}, {{summary}}, and a table row {{#lines}}{{description}} … {{amount}}{{/lines}}"></a></td>
<td valign="top">

`data.json`:

`"client": {"name": "Example Retail Ltd", …}`

`"summary"`: a Markdown table

`"lines"`: three items, such as `"description": "Logo design, three proposals and **two rounds of changes**"`

`"payments": []`

</td>
<td valign="top"><a href="examples/03-tables/"><img src="media/invoice-result.png" width="240" alt="Page 1 of the filled invoice: the client, a summary table, three repeated rows in the styled Details table with the totals, and 'No payment has been received yet.'"></a></td>
</tr>
<tr>
<td valign="top"><code>template.docx</code>: <code>{{client.name}}</code>, <code>{{summary}}</code>, and a table row from <code>{{#lines}}</code> to <code>{{/lines}}</code></td>
<td valign="top">one command:<br><code>paginel-text fill template.docx data.json out/invoice.docx</code></td>
<td valign="top"><code>out/invoice.docx</code> (name it <code>out/invoice.pdf</code> for a PDF)</td>
</tr>
</table>

The table row was repeated once per item and kept the table's style; `**two rounds of changes**`
came out bold; the `summary` value became a real Word table; `payments` is empty, so its row went
away and the template's “No payment has been received yet.” shows instead. Everything else in the
template was copied as it was. The report goes to standard error:

```text
template.docx → out/invoice.docx: 29 values written
Word: blocks kept 6, patched 28, rewritten 1, unrecognized 0; parts rewritten: word/document.xml, word/header1.xml, word/footer1.xml
```

Not sure what a template expects? `paginel-text fields template.docx` lists its placeholders, and
`paginel-text fields template.docx --example` writes a data skeleton to start from.

### Watch the film

The same invoice in 10 seconds: the template, the command and its report, the filled invoice, then a
letter and a newsletter (1080p, no sound;
[download the MP4](https://github.com/paginel/paginel-cli/raw/main/media/paginel-text.mp4), 2.4 MB).

https://github.com/user-attachments/assets/16f1cd8c-6cfb-4e8e-92c5-b044be8e43d9

## How it works: Markdown + a format → PDF

<p align="center">
  <a href="#watch-the-format-film"><img src="media/paginel-format.gif" width="960" alt="paginel-text lays out report.md with larchwood.pformat: the Markdown, the format file, the command, the four pages of the PDF with its boxes, numbered headings, cross-references and captions; then the same Markdown with harbour.pformat"></a>
</p>

You write the text in Markdown. A **format**, one `.pformat` file, holds everything about how it looks:
paper and margins, fonts and colours, a cover with a logo, the table of contents, numbered headings and
captions, boxes, table styles, the header and the footer. It is the same format, and the same engine,
as the *Format* mode of the Paginel app. The binary and a `.pformat` are all you carry around: no Word,
no LaTeX, no fonts to install.

<table>
<tr>
<th>1 · Your Markdown</th>
<th>2 · One command</th>
</tr>
<tr>
<td valign="top">

`report.md`:

```markdown
---
title: "Quarterly review"
style: larchwood.pformat
client: "Example Bakery Ltd"
---

> [!summary]
> Keep the new opening hours, …

# Visits {#sec:visits}

… are in [@fig:visits]; …

![Average visits a day](images/chart.png){#fig:visits}
```

</td>
<td valign="top">

```sh
paginel-text convert report.md out/report.pdf
```

The front matter names the format and gives the cover's fields (`title`, `client`, `author`,
`date`, or any key you add).

The notations are Markdown's, plus a few that the format gives a look to: `{#sec:…}` and
`{#fig:…}` label a heading or a figure, `[@fig:visits]` refers to it, `> [!summary]` is a box.

</td>
</tr>
</table>

**3 · The PDF, laid out by `larchwood.pformat`**: the cover with its logo, the contents, then
“1 Visits”, “figure 1”, “Figure 1. Average visits a day, per quarter”, the “In short” box, the header
and the footer.

<a href="examples/07-format-file/"><img src="media/format-larchwood.png" width="100%" alt="The four pages of out/report.pdf laid out by larchwood.pformat: a cover with the Larchwood Consulting logo, the contents, the report with a box, a numbered heading, a chart with its caption and a striped table, and the next steps"></a>

**The same Markdown with another format**: `--style harbour.pformat` (it wins over `style:`), not a
word of `report.md` changed.

<a href="examples/07-format-file/"><img src="media/format-harbour.png" width="100%" alt="The same four pages laid out by harbour.pformat: a navy cover with an amber rule, serif text, headings numbered 1. and 1.1, captions below, Page 2 of 4 in the footer"></a>

Make your own format from a JSON style sheet and its pictures and fonts, then pack it into one file:

```sh
paginel-text style check house/house.style.json          # reads it, says what is wrong
paginel-text style pack house/house.style.json house.pformat
paginel-text style specimen house.pformat specimen.pdf   # every part of the format, on a few pages
```

The complete example, with both formats and their sources: [examples/07-format-file](examples/07-format-file/).
Everything a format does and every key of the sheet: [Formats](docs/formats.md). A Markdown
*template* with `{{placeholders}}` can name a format too, so `fill` makes the same documents from
data ([Fill a template with a format](docs/formats.md#fill-a-template-with-a-format)).

### Watch the format film

The same report in 18 seconds: the Markdown, the format file, the command, the four pages and what
the format did, then the same Markdown in a second format (1080p, no sound;
[download the MP4](https://github.com/paginel/paginel-cli/raw/main/media/paginel-format.mp4), 2.2 MB).

https://github.com/user-attachments/assets/716d338a-45ea-4973-b809-dbdaccb591fb

### See the PDF while you write: `serve --watch`

<p align="center">
  <a href="https://github.com/paginel/paginel-cli/raw/main/media/paginel-serve.mp4"><img src="media/paginel-serve.gif" width="960" alt="paginel-text serve report.md --watch in a terminal; report.md is edited in the left pane and the PDF on the right follows each save: the title on the cover, a fourth step added on page 4 (the page view goes there and says “page 4 changed”), then style: harbour.pformat, and the whole document takes the other format"></a>
</p>

```sh
paginel-text serve report.md --watch
```

`serve` shows the PDF of a document on a web page of your computer, `http://127.0.0.1:8765/`
(the address is the first line it prints). With `--watch`, every time you save the Markdown, a
picture, the format or the bibliography, the PDF is made again and the page shows it, at the page
you were reading; a change on another page takes you there and says which page changed. Nothing is
written to the disk unless you name a PDF after the document (`serve report.md report.pdf --watch`),
and the page is not reachable from other computers. Ctrl+C stops it.

Write in any editor, or let an AI agent write, and keep the page open beside it.
`--edit-format` opens the document's `.pformat` in a folder beside it, so its sheet can be edited the
same way ([Edit a format live](docs/formats.md#edit-a-format-live)).
The film above is a real recording, 33 seconds
([download the MP4](https://github.com/paginel/paginel-cli/raw/main/media/paginel-serve.mp4), 2.2 MB).

https://github.com/user-attachments/assets/d668c06f-5e0b-4e31-9c3e-91c3b3f1f576

## Examples

<table>
<tr>
<th>Text</th>
<th>Pictures</th>
<th>Tables</th>
</tr>
<tr>
<td valign="top"><a href="examples/01-letter/"><img src="media/letter-result.png" width="240" alt="Page 1 of the filled letter"></a></td>
<td valign="top"><a href="examples/02-images/"><img src="media/news-result.png" width="240" alt="Page 1 of the filled newsletter, with a chart and a lamp picture"></a></td>
<td valign="top"><a href="examples/03-tables/"><img src="media/invoice-result.png" width="240" alt="Page 1 of the filled invoice"></a></td>
</tr>
<tr>
<td valign="top"><a href="examples/01-letter/"><b>A letter</b></a>: values inside sentences, with bold, italics and links; a whole block with a heading and lists; headers and footers; a signature shown only when the data has one.</td>
<td valign="top"><a href="examples/02-images/"><b>A newsletter</b></a>: a logo in the header, sizes such as <code>width 5cm</code> and <code>width 50%</code>, a floating picture with text around it, pictures in table cells.</td>
<td valign="top"><a href="examples/03-tables/"><b>An invoice</b></a>: a Markdown table in a value, a styled table with a repeated row, totals, an empty list.</td>
</tr>
</table>

<details>
<summary><b>Before and after</b>: the letter and newsletter templates next to their results</summary>
<br>

| Template | Result |
|---|---|
| <img src="media/letter-template.png" width="360" alt="Page 1 of the letter template, with its placeholders"> | <img src="media/letter-result.png" width="360" alt="Page 1 of the filled letter"> |
| <img src="media/news-template.png" width="360" alt="Page 1 of the newsletter template, with its placeholders"> | <img src="media/news-result.png" width="360" alt="Page 1 of the filled newsletter"> |

</details>

Four more in [examples/](examples/): [a Markdown report in a company template](examples/04-report/)
(one `{{body}}`, filled from a file), [a Markdown template](examples/05-markdown-template/) (in
French), to Word, PDF or Markdown, [a contract for each client](examples/06-contract/) (in French:
the client's details, a row per service, optional articles numbered by Word), and
[a Markdown report in two formats](examples/07-format-file/) (no template, no data: a `.pformat`). Each
folder has its files, a README and the result.

## Highlights

- **Markdown + a format → PDF.** One `.pformat` file gives any Markdown a cover and a logo, contents,
  numbered headings and captions, cross-references, boxes, headers and footers; the same formats as
  the Paginel app ([Formats](docs/formats.md)).
- **A live PDF while you write.** `serve --watch` shows the PDF on a local page and makes it again at
  each save, at the page you were reading; `--edit-format` does the same for the format's sheet
  ([serve](docs/cli-reference.md#serve)).
- **Your template stays yours.** Everything the fill does not touch is copied byte for byte: styles,
  theme, numbering, headers and footers, section and page settings, fields, comments, bookmarks.
- **Values are Markdown.** In a sentence, a value takes the placeholder's own font; alone in its
  paragraph, it can become headings, lists, tables, pictures and footnotes, in the template's styles.
- **Loops and conditions**, Mustache style: repeat table rows, paragraphs or list items with
  `{{#items}}…{{/items}}`; show something only when a list is empty or a value missing with
  `{{^items}}…{{/items}}`.
- **Placeholders beyond the body**: tables, headers and footers, footnotes, text boxes, content
  controls and hyperlinks ([where](docs/where-tags-work.md)).
- **Word, PDF or Markdown out**: `.docx`, `.pdf` (PDF/A with `--pdfa`) or `.md`, from a `.docx` or a
  `.md` template.
- **Made for programs and AI agents**: `fields --schema` gives the JSON Schema of the data,
  `--strict` fails instead of leaving gaps, `--json` prints a machine-readable report.
- **Works offline**: no telemetry, no account, no online service ([Privacy](#privacy-works-offline)).

## Install

**Linux** (x86_64, glibc 2.35 or later: Ubuntu 22.04, Debian 12, Fedora 36 and later) and **macOS**
(Apple silicon, from version 0.4.2), in a terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/paginel/paginel-cli/main/install.sh | sh
```

**Windows** 10 and 11 (x64), in PowerShell:

```powershell
irm https://raw.githubusercontent.com/paginel/paginel-cli/main/install.ps1 | iex
```

Then `paginel-text --version`. The script downloads the archive of the latest release, checks it
against `SHA256SUMS.txt`, and installs `paginel-text` for you alone, with no administrator rights:
in `~/.local/bin` on Linux and macOS (if that folder is not on your `PATH`, it gives you the line to add), in
`%LOCALAPPDATA%\Programs\paginel-text` on Windows, added to your user `PATH` (open a new terminal).
Read them first if you like: [install.sh](install.sh), [install.ps1](install.ps1).

- **Update**: run the same line again.
- **Pin a version** in scripts and CI, so that a new release never changes your documents by
  surprise: `curl -fsSL https://raw.githubusercontent.com/paginel/paginel-cli/main/install.sh | PAGINEL_CLI_VERSION=0.4.3 sh`;
  in PowerShell, `$env:PAGINEL_CLI_VERSION = "0.4.3"` before the line. `PAGINEL_CLI_DEST` installs
  into another folder.
- **Uninstall**: delete the file (`rm ~/.local/bin/paginel-text`); on Windows, the folder above and
  its entry in your user `PATH`.

**macOS**: Apple silicon only (M1 and later; not Intel Macs). The binary is not signed by Apple: the
install script removes the quarantine mark that a download puts on it; if you download the archive
with a browser instead, run `xattr -d com.apple.quarantine paginel-text` once before the first
start. Each
archive holds a folder of the same name with `paginel-text` (`paginel-text.exe` on Windows), a short
`README.md`, the `LICENSE` and `THIRD-PARTY-LICENSES.txt`. There is no build yet for ARM Linux or
Alpine (musl).

<details>
<summary><b>Install by hand</b>: download, check and copy, without the script</summary>

| System | Archive (version 0.4.3) |
|---|---|
| Linux x86_64, glibc 2.35 or later (Ubuntu 22.04, Debian 12, Fedora 36 and later) | `paginel-text-0.4.3-x86_64-unknown-linux-gnu.tar.gz` |
| Windows 10 and 11, x64 | `paginel-text-0.4.3-x86_64-pc-windows-msvc.zip` |
| macOS, Apple silicon | `paginel-text-0.4.3-aarch64-apple-darwin.tar.gz` (on macOS, `shasum -a 256 -c` instead of `sha256sum -c`; then `xattr -d com.apple.quarantine paginel-text`) |

**Linux**, in a terminal:

```sh
VERSION=0.4.3
NAME=paginel-text-$VERSION-x86_64-unknown-linux-gnu
curl -fsSLO https://github.com/paginel/paginel-cli/releases/download/v$VERSION/$NAME.tar.gz
curl -fsSLO https://github.com/paginel/paginel-cli/releases/download/v$VERSION/SHA256SUMS.txt
grep " $NAME.tar.gz\$" SHA256SUMS.txt | sha256sum -c -
tar -xzf $NAME.tar.gz
mkdir -p ~/.local/bin && mv $NAME/paginel-text ~/.local/bin/
~/.local/bin/paginel-text --version
```

- **`PATH`**: if `paginel-text --version` says “command not found”, add `~/.local/bin` to your
  `PATH`: `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc` (or `~/.zshrc` for zsh), then
  open a new terminal.
- **glibc**: `ldd --version` shows your glibc version (2.35 or later is needed).
- **Update**: run the same commands with the new `VERSION`.

**Windows**, in PowerShell:

```powershell
$Version = "0.4.3"
$Name = "paginel-text-$Version-x86_64-pc-windows-msvc"
$Base = "https://github.com/paginel/paginel-cli/releases/download/v$Version"
Invoke-WebRequest "$Base/$Name.zip" -OutFile "$Name.zip"
Invoke-WebRequest "$Base/SHA256SUMS.txt" -OutFile "SHA256SUMS.txt"
$Expected = ((Select-String -Path SHA256SUMS.txt -SimpleMatch " $Name.zip").Line -split '\s+')[0]
if ((Get-FileHash "$Name.zip" -Algorithm SHA256).Hash -ne $Expected) { throw "SHA-256 does not match" }
Expand-Archive "$Name.zip" -DestinationPath . -Force
$Dest = "$env:LOCALAPPDATA\Programs\paginel-text"
New-Item -ItemType Directory -Force $Dest | Out-Null
Copy-Item "$Name\paginel-text.exe" $Dest -Force
& "$Dest\paginel-text.exe" --version
```

To call `paginel-text` from anywhere, add that folder to your user `PATH` once, then open a new
terminal:

```powershell
$UserPath = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$UserPath;$env:LOCALAPPDATA\Programs\paginel-text", "User")
```

</details>

The `.exe` needs no Visual C++ runtime. It is not signed by Microsoft during the beta: SmartScreen
may warn if you start it from the Explorer; run from PowerShell or `cmd.exe`, it starts without a
prompt. Messages follow the Windows display language (French or English); `--lang en` or
`--lang fr` chooses.

## Quick start (60 seconds)

**1. A template.** Any `.docx` works. To try without opening Word, start from Markdown (the
commands below are for a Linux shell; on Windows, write the two files with a text editor, in
UTF-8):

```sh
mkdir paginel-demo && cd paginel-demo
cat > hello.md <<'EOF'
# Hello {{name}}!

Your order **{{order}}** ships on {{date}}.

{{notes}}
EOF
```

**2. The data**, as JSON:

```sh
cat > data.json <<'EOF'
{
  "name": "Ada",
  "order": "A-1042",
  "date": "*Friday 13 November*",
  "notes": "Good to know:\n\n- the parcel is **2 kg**;\n- it needs a signature."
}
EOF
```

**3. Fill it:**

```sh
paginel-text fill hello.md data.json hello.docx     # Word
paginel-text fill hello.md data.json hello.pdf      # or a PDF
```

```text
hello.md → hello.docx: 4 values written
hello.md → hello.pdf: 4 values written
```

`hello.docx` has a *Heading 1* “Hello Ada!”, a sentence with *Friday 13 November* in italics, a
paragraph and a real Word bullet list.

Now do the same with a real Word template: open Word, type `Dear {{name}},` and, alone on its own
line, `{{notes}}`; save it as `letter.docx`, and run (no Word at hand? start from
[examples/01-letter](examples/01-letter/)):

```sh
paginel-text fill letter.docx data.json letter-filled.docx
```

The report goes to standard error; the numbers on the `Word:` line depend on your document:

```text
letter.docx → letter-filled.docx: 2 values written
data keys not used (2): date, order
Word: blocks kept 0, patched 2, rewritten 2, unrecognized 0; parts rewritten: word/document.xml, word/numbering.xml
```

The fonts, styles, header and footer of your template stay as they were; `{{notes}}` becomes a
paragraph and a real Word bullet list. The report says which data keys the template did not use.

No JSON file at hand? Give the values on the command line:

```sh
paginel-text fill letter.docx letter-filled.docx --set name=Ada --set notes="Bring the **blue** folder."
```

And to see what a template expects:

```text
$ paginel-text fields letter.docx
name   Markdown, inline [body]
notes  Markdown, block (paragraphs, lists, tables, images) [body]
```

## What's in the box

| Command | Does |
|---|---|
| `paginel-text fill TEMPLATE [DATA] OUTPUT` | fills a `.docx`, `.dotx`, `.docm`, `.dotm` or `.md` template; writes `.docx`, `.pdf` or `.md` |
| `paginel-text fields TEMPLATE` | lists the placeholders a template expects; `--schema` gives a JSON Schema of the data, `--example` a data skeleton |
| `paginel-text convert IN OUT` | converts between Word, Markdown, text and PDF (`.docx` `.md` `.txt` `.pdf` → `.docx` `.md` `.txt` `.pdf`); `--style house.pformat` lays a Markdown file out with a format |
| `paginel-text style …` | formats: `check`, `pack` a sheet and its pictures into one `.pformat`, `unpack`, `specimen`, `schema`, `list` |
| `paginel-text info FILE`, `save ORIGINAL EDITED OUT` | what was understood of a document; write edits made in Markdown back into the original `.docx` |

**Placeholders** (a Mustache-compatible subset):

| Tag | Means |
|---|---|
| `{{name}}`, `{{client.address}}` | the value, as Markdown |
| `{{&name}}`, `{{{name}}}` | the value as plain text (no Markdown) |
| `{{#items}}…{{/items}}` | repeat for each item of a list (a piece of a line, paragraphs and list items, **table rows**), or show if true |
| `{{^items}}…{{/items}}` | show only if missing, false or empty |
| `{{.}}` | the current item of a list of plain values |
| `{{! note }}` | a comment, removed |

**Values are Markdown**: `**bold**`, `*italic*`, links, `` `code` ``, footnotes, headings, lists,
quotes, tables, pictures (`![logo](logo.png "width 4cm")`), page breaks, a little HTML for colours
and sizes. A placeholder inside a sentence gets the inline part, in the placeholder's own font; a
placeholder alone in its paragraph can become headings, lists, tables and pictures, styled with
**the template's own styles**.

**What stays as it was**: everything the fill does not touch is copied byte for byte from your
template: styles, theme, numbering, headers and footers, section and page settings, fields, comments,
bookmarks. A table row repeated with `{{#items}}` keeps its table style, borders and widths.
Placeholders work in the body, tables, headers and footers (first page, even pages, every section),
footnotes, text boxes, content controls and hyperlinks ([where](docs/where-tags-work.md)).

**Safe for automation**: it works [offline](#privacy-works-offline); pictures named in the data are
read only from the data's folder unless you allow more; a value is never read for tags; `--strict`
fails (exit code 3) instead of leaving gaps; `--json` prints a machine-readable report. Exit codes,
options and messages: [docs/cli-reference.md](docs/cli-reference.md).

## Privacy: works offline

`paginel-text` works entirely offline. It never opens a network connection itself: no telemetry,
no metrics, no update check, no account, no online service. Its only networking code is the local web
page of [`serve`](docs/cli-reference.md#serve), which listens on `127.0.0.1` (this computer) only while
you run that command, and connects to nothing.

- **Only your files.** It reads only the files you give it and the pictures they name, and it writes
  only the output file you ask for: no cache, no configuration, no log.
- **Web pictures are never downloaded.** A picture given as a web address (`![logo](https://…)`)
  becomes a grey “image to provide” frame, with a warning; `--strict` makes it an error (exit code 3,
  nothing written):

  ```text
  warning: image “https://example.org/logo.png” of logo not read (network address: never downloaded, give a file): grey “image to provide” frame (body, block 2: “{{logo}}”)
  ```

- **Good to know**: if a file or picture path points to a network share (on Windows, for example
  `\\server\share\logo.png` or `//server/share/logo.png`), your operating system fetches it from
  that share, as it would for any program. Pictures named in the data cannot point there unless you
  pass `--allow-any-path`; a Markdown file you convert, and the pictures typed in a `.md` template,
  can.
- **Your results can still point online.** Links in your data stay links in the result, and a `.md`
  output keeps a web picture's address as text: whoever opens the result can follow them.

Check it yourself on Linux: `strace -f -qq -e trace=network -o net.log paginel-text fill template.docx data.json out.docx`
leaves `net.log` empty.

- **`serve` writes nothing either** (unless you name a PDF to write): its PDF is made in memory, and its page loads nothing from the
  internet (the PDF viewer is inside the binary). It refuses requests that do not come by a local
  address; `--host 0.0.0.0` opens it to your local network, without a password.

## Documentation

| Page | |
|---|---|
| [Template syntax](docs/template-syntax.md) | tags, names, inline or block, what counts as empty |
| [Markdown values](docs/markdown-values.md) | what Markdown does in a value, and what Word receives |
| [Pictures](docs/images.md) | paths, formats, sizes, floating pictures, pictures in tables and headers |
| [Tables](docs/tables.md) | a Markdown table in a value, or a template table with repeated rows |
| [Loops and conditions](docs/loops-and-conditions.md) | sections over runs, paragraphs and rows; contexts; nesting; errors |
| [Where placeholders work](docs/where-tags-work.md) | headers, footers, footnotes, text boxes, content controls, hyperlinks |
| [Data](docs/data.md) | JSON, `--set`, standard input, the report; from Python, Node, the shell, CI |
| [Fields](docs/fields.md) | what a template expects: tree, JSON Schema, data skeleton |
| [Command-line reference](docs/cli-reference.md) | every command, option, exit code, message, and the JSON output |
| [Converting](docs/convert.md) | `paginel-text convert`, the Markdown front matter, `save` |
| [Formats](docs/formats.md) | Markdown laid out by a `.pformat`: using a format, the notations it reads, making your own |
| [Recipes](docs/recipes.md) | company template from Markdown, a shared company format, reports to PDF in CI, mail merge, Python, Node, GitHub Actions, Docker, AI agents |
| [Limitations](docs/limitations.md) · [Troubleshooting](docs/troubleshooting.md) · [FAQ](docs/faq.md) | |

Seven worked [examples](examples/), each with its files and result: a letter, pictures, tables (an
invoice), a report from Markdown, a Markdown template, a contract per client, and a report in two
formats.

## Licence

- `paginel-text` (the binary) is **free**, for any use: at work, on servers, in CI and containers,
  in commercial projects. It is **proprietary**: its source code is not published, and you may not
  modify it, sell it or distribute it on its own (it may go, unmodified, into container, CI and
  virtual machine images). The documents you make with it are yours. See [LICENSE](LICENSE).
- It is provided **“as is”, without warranty** of any kind, and the author accepts **no liability**
  for any damage from its use, to the extent permitted by law. There is no obligation of support,
  corrections or new versions: check what it produces before you rely on it.
- The third-party components it includes are listed, with their licences, in
  `THIRD-PARTY-LICENSES.txt` inside each archive.
- The **documentation and examples** in this repository are under
  [MIT No Attribution](docs/LICENSE): copy them into your projects freely.

Questions, bugs: [open an issue](https://github.com/paginel/paginel-cli/issues), or write to
hello@paginel.com. Security: [SECURITY.md](SECURITY.md).

---

# Paginel Text – CLI (français)

**[Paginel](https://paginel.com)** est le traitement de texte qui complète Word et Google Docs, ou les
remplace. Vos `.docx` restent des `.docx` ; vos agents IA y écrivent aussi. Fait en France.
**Paginel Text – CLI** en est la version en ligne de commande : le même moteur que l'application,
en une commande, `paginel-text`, pour vos scripts, vos serveurs et vos agents. L'application de
bureau (macOS, Windows, Linux) est gratuite et sans compte :
[la télécharger sur GitHub](https://github.com/paginel/paginel-text/releases/latest).

**Remplir des modèles Word avec du Markdown, ou mettre en page un Markdown avec un format, en ligne
de commande.** Tapez des `{{champs}}` dans un
document Word, gardez vos styles, en-têtes, logos et styles de tableau, et `paginel-text` les remplit
depuis un JSON. Les valeurs sont du Markdown : un mot dans une phrase, un nom en gras, un lien, une
image, un tableau, ou un rapport entier avec titres, listes et notes. Le résultat est un `.docx` qui
s'ouvre dans Word comme si vous l'aviez tapé, ou un PDF.

```sh
paginel-text fill modele.docx donnees.json resultat.docx
```

- **Installer**, en une ligne (le script télécharge la dernière version, la vérifie par
  `SHA256SUMS.txt` et installe `paginel-text` pour vous seul, sans droits d'administrateur) :
  sous Linux x86_64 (glibc 2.35 ou plus récente),
  `curl -fsSL https://raw.githubusercontent.com/paginel/paginel-cli/main/install.sh | sh` ;
  sous Windows 64 bits, dans PowerShell,
  `irm https://raw.githubusercontent.com/paginel/paginel-cli/main/install.ps1 | iex` ; sous macOS
  (Apple silicon, depuis la 0.4.2), la même ligne que sous Linux.
- **Balises** : `{{nom}}` (Markdown), `{{&nom}}` (texte brut), `{{#liste}}…{{/liste}}` (répéter un
  morceau de ligne, des paragraphes, des éléments de liste ou des lignes de tableau ; afficher si
  vrai), `{{^liste}}…{{/liste}}` (afficher si absent ou vide), `{{! commentaire }}`. Les noms peuvent
  porter des accents (`{{date_début}}`).
- **Où** : le corps, les tableaux, les en-têtes et pieds de page (première page, pages paires, toutes
  les sections), les notes de bas de page, les zones de texte, les contrôles de contenu et les liens.
- **Fidèle** : tout ce que le remplissage ne touche pas est recopié octet pour octet depuis le modèle.
- **Pour les programmes et les agents** : `paginel-text fields modele.docx --schema` donne le schéma
  JSON des données ; `--strict` échoue (code 3) plutôt que de laisser des trous ; `--json` donne le
  rapport en JSON.
- **Hors ligne**, sans compte (ci-dessous) ; messages en français quand votre système est en
  français (la langue de l'affichage sous Windows ; `--lang fr` ou `PAGINEL_LANG=fr` pour forcer).
- **Exemples** ([examples/](examples/)) : une lettre, une lettre d'information avec images, une
  facture, un rapport Markdown dans un modèle d'entreprise, un modèle Markdown de compte rendu de
  réunion, en français ([05-markdown-template](examples/05-markdown-template/)), et un contrat
  pré-rempli pour chaque client, en français ([06-contract](examples/06-contract/)). **Documentation**
  (en anglais) : [docs/](docs/).
- **Markdown + format → PDF** : sans Word, un Markdown mis en page par un fichier de format `.pformat`
  (couverture et logo, sommaire, polices et couleurs, titres et légendes numérotés, renvois, encadrés,
  en-têtes et pieds) : `paginel-text convert rapport.md rapport.pdf`, le `.md` disant
  `style: maison.pformat` ; `--style autre.pformat` donne au même texte un autre aspect. Le binaire et
  un `.pformat` suffisent ; un format se fait d'une feuille JSON et de ses images
  (`paginel-text style pack`). Exemple : le même rapport dans deux formats
  ([07-format-file](examples/07-format-file/)) ; [Formats](docs/formats.md), en anglais.
- **Le PDF en direct** : `paginel-text serve rapport.md --watch` montre le PDF sur une page web de
  votre ordinateur (`http://127.0.0.1:8765/`) ; à chaque enregistrement du Markdown, d'une image ou du
  format, le PDF est refait et la page le montre, à la page lue ; une modification ailleurs y mène.
  Rien n'est écrit sur le disque, sauf si vous nommez un PDF après le document
  (`serve rapport.md rapport.pdf --watch`). `--edit-format` ouvre le `.pformat` du document pour le modifier de
  la même façon ([film](media/paginel-serve.mp4)).

**Confidentialité : tout hors ligne.** `paginel-text` fonctionne entièrement hors ligne. Il n'ouvre
lui-même aucune connexion réseau (son seul code réseau est la page locale de `serve`, sur `127.0.0.1`,
pendant que cette commande tourne) : ni télémétrie, ni
métriques, ni recherche de mise à jour, ni compte, ni service en ligne. Une image `![…](https://…)`
donnée par une adresse web n'est jamais téléchargée : elle devient un cadre gris « image à fournir »,
avec un avertissement (`--strict` en fait une erreur). Il ne lit que les fichiers que vous lui donnez
et les images qu'ils désignent, et n'écrit que le fichier de sortie demandé (ni cache, ni
configuration, ni journal). Bon à savoir : si un chemin de fichier ou d'image désigne un partage
réseau (sous Windows, par exemple `\\serveur\partage\logo.png` ou `//serveur/partage/logo.png`),
c'est votre système qui va le chercher sur ce partage, comme pour n'importe quel programme ; les
images nommées dans les données ne le peuvent pas sans `--allow-any-path` ; un fichier Markdown que
vous convertissez, et les images écrites dans un modèle `.md`, le peuvent : sous Windows, relisez un
Markdown écrit par quelqu'un d'autre avant de le convertir. Vos résultats peuvent pointer en ligne :
les liens de vos données restent des liens, et une sortie `.md` garde l'adresse d'une image web ; qui
ouvre le résultat peut les suivre.

**Licence** : le binaire est gratuit, pour tout usage, y compris au travail, sur un serveur, en
intégration continue, dans des conteneurs et dans des projets commerciaux. C'est un logiciel
propriétaire : son code source n'est pas publié, et vous ne pouvez ni le modifier, ni le vendre, ni
le diffuser seul (il peut aller, non modifié, dans des images de conteneur, d'intégration continue
ou de machine virtuelle). Il est fourni « en l'état », sans garantie d'aucune sorte et sans responsabilité de l'auteur
dans les limites permises par la loi, sans obligation d'assistance, de correction ni de nouvelle
version ([LICENSE](LICENSE)). Les documents que vous faites sont à vous. La documentation et les
exemples sont sous licence MIT No Attribution.

Contact : hello@paginel.com — [paginel.com](https://paginel.com).
