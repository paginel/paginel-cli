# 06 — A contract for each client (in French)

A service contract (*contrat de prestation de services*) written once, in Word, by the company that
signs it. Each new client gets their own copy, filled from a small JSON file: the client’s company
details, the services and prices, and the optional articles that apply to them. The result is an
ordinary Word file, with the template’s styles, header, footer and numbered articles: the people who
negotiate the contract go on working on it in Word, with track changes and comments.

```sh
cd examples/06-contract
mkdir -p out
paginel-text fill template.docx clients/atelier-mercier.json out/contrat-atelier-mercier.docx
paginel-text fill template.docx clients/cabinet-roussel.json out/contrat-cabinet-roussel.docx
```

![Page 1 of out/contrat-atelier-mercier.docx](out/contrat-atelier-mercier.png)

The result: [out/contrat-atelier-mercier.docx](out/contrat-atelier-mercier.docx), and the same as a
PDF: [out/contrat-atelier-mercier.pdf](out/contrat-atelier-mercier.pdf).

## What to look at

| In the template | In the client’s file | In the result |
|---|---|---|
| `{{client.raison_sociale}}, {{client.forme}} au capital de {{client.capital}}…` | `"client": {…}` | the client’s legal details, inside the sentence that introduces the parties |
| `{{&client.siren}}`, `{{&contrat.numero}}` in the header | `"000 000 002"`, `"BS-2026-031"` | `&` means plain text: a number is never read as Markdown |
| `{{objet}}` alone in its paragraph | a sentence with **bold** | the subject of the contract, in the template’s body style |
| `{{#prestations}}` … `{{/prestations}}` in a table row | three services for Atelier Mercier, two for Cabinet Roussel | one row per service; the totals rows stay under them |
| `{{#clauses.confidentialite}}` … `{{/clauses.confidentialite}}` around a whole article | `"deux ans"` or `false` | the article is there, with the duration in its sentence, or it is not there at all |
| `{{#clauses.donnees_personnelles}}` … | `true` or `false` | the same for the data protection article |
| `{{#paiement.acompte}}Un acompte de {{paiement.acompte}}…{{/paiement.acompte}}` inside a sentence | a text or `false` | the deposit sentence shows only for the clients who pay one |
| `{{conditions_particulieres}}` | a Markdown list, or `false` | a real Word bullet list, under its own article |

**The articles are numbered by Word**, not typed: *Heading 1* is linked to a list whose label is
“Article %1 —”. When an optional article is left out, the next ones are renumbered. Atelier Mercier
gets seven articles (with confidentiality and special conditions); Cabinet Roussel gets six (with data
protection, without the other two), numbered 1 to 6 with no gap.

`paginel-text` does not compute anything: the amounts and totals are in the client’s file, written by
whatever prepares it (your quote tool, a spreadsheet, a script, an AI agent).

## Try

- One contract per client in the folder:

  ```sh
  for file in clients/*.json; do
    paginel-text fill template.docx "$file" "out/contrat-$(basename "$file" .json).docx"
  done
  ```

- Add `--strict`: a key missing from a client’s file (a misspelled `clauses.confidentialité`, a
  forgotten `paiement`) stops the fill and writes nothing. Write `false` to leave an article out on
  purpose.
- See every placeholder the template expects, and where: `paginel-text fields template.docx`.
- Make a PDF to send for signature instead: `out/contrat-atelier-mercier.pdf` as the output.
