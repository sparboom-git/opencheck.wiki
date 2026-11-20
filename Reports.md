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
2. Give it a *Name* (`K&K-rapport` by default) and choose the *Phase*:
   Disp, PF, MP, UBP, UFP or SU (dispositionsforslag, projektforslag,
   myndighedsprojekt, udbudsprojekt, udførelsesprojekt, som udført), or
   none. The project's phase from *File → Settings* is suggested.
3. Leave *Revision* empty, as Danish practice has it: the report has no
   revision until it is issued, which makes it A. The project's own label
   (e.g. `P01`) can be typed instead.
4. Click *Create*. Pictures of every issue are taken first.

A new report starts with the chapters of C402: *Indledning*, *Grundlag*
with *Bygningsmodeller* and *Software*, *Konsistens- og kollisionskontrollen*
with *Generelle bemærkninger*, *Egenskaber*, *Informationsniveau*,
*Geometri*, *Kollisioner* and *Visuelle kontroller*, and *Konklusion*.

## Blocks

The report is made of blocks. Select a block under *Contents* (or click it in
the preview) to edit it.

- *Add block* adds a block after the selected one.
- The arrows move the selected block up or down.
- The bin deletes it (*Delete block…*). Earlier revisions keep theirs.

| Block | Content |
|---|---|
| *Tekst (frit afsnit)* | A blank section: a heading and free text, with pictures if you like |
| *Indledning* | Project, prepared by, checked by, company and disciplines, with the revision's date and phase and a text |
| *Bygningsmodeller* | The model files of the revision with their versions and companies |
| *Software* | The OpenCheck version and the rulesets, with a text on how the check was done besides OpenCheck |
| *Afsnit: Egenskaber* | Issues about missing information |
| *Afsnit: Geometri* | Issues about duplicates and clearances |
| *Afsnit: Kollisioner* | Issues about clashes |
| *Afsnit: Informationsniveau* | The [information checks (LOD)](Information-requirements-LOD): how they were done and the fill rates per IFC file and building part; with the classification codes checked, also a card on the codes |
| *Afsnit: Visuelle kontroller* | The [documented checks](Documented-checks) |
| *Issues* | Issues chosen by filter only |

Every block has:

| Setting | Meaning |
|---|---|
| *Heading* | The heading. Chapters and sections are numbered (1, 2, 2.1, …) |
| *Level* | *Chapter* or *Section* |
| *Start on a new page* | A page break before the block, in the PDF and in Word |
| *Text* / *Comment above the data* | The text of a text block, or the comment above the data of the others. Blank lines start a new paragraph |
| *Pictures* | Screenshots shown after the text, see below |

Blocks with issues also have **Show issues** with filters for *Criticality*,
*Status*, *Responsible* and *Rulesets*. Nothing chosen in a row shows all of
it. Below, each issue can be unticked to leave it out, and given a *Comment
in the report*. The blocks with documented checks and information checks
list them with a tick each, to leave one out.

**The introduction block** has two groups of fields. *Prepared by*,
*Checked by*, *Company* and *Disciplines* belong to the report and are
kept for its next revisions. *Phase* and *Date* under *This revision*
belong to the revision shown: the date is printed as typed (`2026-11-04`
or `04.11.2026`); empty, it is the date the revision is issued, or made
while a draft. The revision label is given when the revision is issued or
made.

### Pictures in a block

Any block can carry screenshots, for something seen in the model that the
data does not show.

- *Paste picture* takes the picture on the clipboard, e.g. a screenshot
  taken with Win+Shift+S. Ctrl+V while the block is open does the same.
- *Add picture…* picks a PNG file.
- Each picture shows as a thumbnail with *Remove*.

The pictures follow the text of the block in the PDF, in Word and in the
preview, sized to the layout: a wide screenshot as wide as the text
column, a small crop at its own size (at least half the column), a tall one
kept to half a page. They are saved with the project like the issue
pictures.

## Revisions and phases

A report belongs to a phase and keeps its revisions. Each revision freezes
its data when it is made: the issues with their pictures, the models, the
rulesets, the documented checks and the information checks. Every revision
stays in the project and can be opened and exported again.

**Issue a revision**

1. Click *Issue revision…*.
2. *Revision* shows the label the revision is issued as: `A` for a report
   without one, else its label. Change it if the project uses other
   labels.
3. Fill in *Issued by* and *Change* (e.g. "Updated after the check of
   14/11").
4. Click *Issue and lock*. The revision is locked and reads the same from
   then on; its introduction and name are frozen with it.

**New data, new version**

1. Run the check again on the new models and update the issues.
2. Click *Update data → new version*. Texts, choices and comments are taken
   over; the issues, pictures, models and checks are taken anew.
3. Choose between the **next revision** of the phase (B after A, and so
   on) and a **new phase**: the following phase is suggested, and the new
   version starts without a revision again, so its first issue is A of the
   new phase.
4. If the current revision is still a draft, you first choose between
   *Renew the data of …* (stay in the draft) and *Lock …, then a new
   version…*.

The list under *Revisions* shows each revision with its phase, label and
status; click one to open it. The first page of the report has a table of
the revisions with phase, revision, date, issued by and change.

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
| *Foreløbigt tryk* | A tick: the preview and both exports carry a "Foreløbigt tryk" watermark across every page, for a trial print that is clearly not the valid document |

The file is named after the project, the report, the phase and the
revision, e.g. `Skolen-K&K-rapport-PF-revA.pdf`. Pictures of the issues are
taken before the export when needed. OpenCheck sets the PDF itself; no
other program is needed.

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
| `{{revision}}` | Revision label, e.g. A; – while there is none |
| `{{date}}` | Date of the revision as typed; else issued, or created while a draft |
| `{{status}}` | Udsendt or Kladde |
| `{{prepared_by}}` | Prepared by |
| `{{checked_by}}` | Checked by |
| `{{company}}` | Company |
| `{{disciplines}}` | Disciplines |
| `{{phase}}` | Phase, e.g. Projektforslag (PF) |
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
- Send trial prints with *Foreløbigt tryk* on, and issue the revision
  before you send the valid PDF, so the sent version stays as it was.
- Start a new phase rather than a new report when the project moves on:
  the texts come along, and the revision table tells the whole story.
