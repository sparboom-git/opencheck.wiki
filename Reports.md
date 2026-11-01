# Reports

**English** · [Dansk](Rapporter)

[User guide](User-guide) › Reports

The **Report** tab writes the documentation of the check, after the Danish
C402 practice for consistency and clash checks. The report itself is in
Danish; the program's buttons are in English.

The tab has three columns: the reports, revisions and contents on the left,
the editor of the chosen block in the middle and the preview on the right.

## Creating a report

1. Open the **Report** tab and click **Create report** (later reports: **+**
   next to the report list).
2. Give it a *Name* (`K&K-rapport` by default) and a *First revision*
   (`A`, or the project's own label, e.g. `P01`).
3. Click *Create*.

A new report starts with the chapters of C402: *Indledning*, *Grundlag*
with *Bygningsmodeller* and *Software*, *Konsistens- og kollisionskontrollen*
with *Generelle bemærkninger*, *Egenskaber*, *Geometri*, *Kollisioner* and
*Visuelle kontroller*, and *Konklusion*.

## Blocks

The report is made of blocks. Select a block under *Contents* (or click it in
the preview) to edit it.

- *Add block* adds a block after the selected one.
- The arrows move the selected block up or down.
- The bin deletes it (*Delete block…*). Earlier revisions keep theirs.

| Block | Content |
|---|---|
| *Tekst* | A heading and free text |
| *Indledning* | Project, prepared by, checked by, company, disciplines and phase, with a text |
| *Bygningsmodeller* | The model files of the revision with their versions and companies |
| *Software* | The OpenCheck version and the rulesets, with a text on how the check was done besides OpenCheck |
| *Afsnit: Egenskaber* | Issues about missing information |
| *Afsnit: Geometri* | Issues about duplicates and clearances |
| *Afsnit: Kollisioner* | Issues about clashes |
| *Afsnit: Visuelle kontroller* | The [documented checks](Documented-checks) |
| *Issues* | Issues chosen by filter only |

Every block has:

| Setting | Meaning |
|---|---|
| *Heading* | The heading. Chapters and sections are numbered (1, 2, 2.1, …) |
| *Level* | *Chapter* or *Section* |
| *Start on a new page* | A page break before the block, in the PDF and in Word |
| *Text* / *Comment above the data* | The text of a text block, or the comment above the data of the others. Blank lines start a new paragraph |

Blocks with issues also have **Show issues** with filters for *Criticality*,
*Status*, *Responsible* and *Rulesets*. Nothing chosen in a row shows all of
it. Below, each issue can be unticked to leave it out, and given a *Comment
in the report*.

Date and revision in the introduction come from the revision. The other
fields are kept for the report's next revisions.

## Revisions

A report keeps its revisions (A, B, … or your own labels). Each revision
freezes its data when it is made: the issues with their pictures, the
models, the rulesets and the documented checks. Every revision stays in the
project and can be opened and exported again.

**Issue a revision**

1. Click *Issue revision…*.
2. Fill in *Issued by* and *Change* (e.g. "Updated after the check of
   14/11").
3. Click *Issue and lock*. The revision is locked and reads the same from
   then on.

**New data, new revision**

1. Run the check again on the new models and update the issues.
2. Click *Update data → new revision*. Texts and choices are taken over; the
   issues, pictures and models are taken anew.
3. If the current revision is still a draft, you choose between *Renew the
   data of …* (stay in the draft) and *Lock …, then a new revision*.

The list under *Revisions* shows each revision with its status; click one to
open it. The first page of the report has a table of the revisions.

## Preview

The preview on the right has two modes:

| Mode | What it shows |
|---|---|
| *Pages* | The A4 pages as they print and export to PDF, with page header and footer |
| *Draft* | The report's text at once, without pages. Quicker while writing |

A block chosen on the left is scrolled into view; a block clicked in the
preview is opened in the editor. Page breaks set with *Start on a new page*
show in both the preview and the exports.

## Export

| Button | What it writes |
|---|---|
| *Export PDF…* | The revision shown as a PDF, page for page as in the preview |
| *Export Word…* | The revision shown as a Word document made from the report template |

Pictures of the issues are taken before the export when needed. OpenCheck
sets the PDF itself; no other program is needed.

## The Word template

Reports are made from a Word template. The PDF and the preview follow the
same template, so the two read alike.

1. *File → Settings… → Reports → Save standard template…* saves the
   standard template (`OpenCheck report template.docx`).
2. Change it in Word: logo, page header and footer, page numbers, margins,
   the text on the first page, and the styles *Normal*, *Heading 1* and
   *Heading 2* (font, size, colour, bold, spacing).
3. *File → Settings… → Choose template…* and pick the file (`.docx` or
   `.dotx`). *Use the standard template* goes back.

Fields are written as `{{name}}` in the text, the header or the footer and
are replaced by the report's values. `{{revisions}}` and `{{content}}` must
each stand alone in a paragraph. Pictures in the template must be PNG, JPEG
or SVG to show in the PDF. The preview follows the template file as it is
saved.

| Field | Holds |
|---|---|
| `{{project}}` | Project name |
| `{{report}}` | Report name |
| `{{revision}}` | Revision label, e.g. A |
| `{{date}}` | Date of the revision (issued, or created while a draft) |
| `{{status}}` | Udsendt or Kladde |
| `{{prepared_by}}` | Prepared by |
| `{{checked_by}}` | Checked by |
| `{{company}}` | Company |
| `{{disciplines}}` | Disciplines |
| `{{phase}}` | Phase |
| `{{data_date}}` | Date the data was taken from the check |
| `{{today}}` | Date of the export |
| `{{opencheck}}` | OpenCheck version |
| `{{revisions}}` | The revision table |
| `{{content}}` | The report's chapters |

## Tips

- Write the general remarks and the conclusion last, after the issues are
  settled.
- Use *Draft* while writing and *Pages* before exporting, to check page
  breaks.
- Issue the revision before you send the PDF, so the sent version stays as
  it was.
