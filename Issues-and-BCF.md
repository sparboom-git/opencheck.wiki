# Issues and BCF

**English** · [Dansk](Issues-og-BCF)

[User guide](User-guide) › Issues and BCF

An **issue** is a problem to be solved by someone: one or more findings with
a title, a criticality, responsible disciplines and a viewpoint. Issues are
what goes into the report, the BCF file, the Excel workbook and Dalux.

The issues are on the **Issues** tab in the right panel of the Check tab.

## Creating issues

1. In *Results*, tick the findings (Ctrl+click, Shift+click or whole
   groups).
2. Click *Add to issues* (or *Add as one issue*). The arrow next to it gives
   *As n separate issues* and *Add to an existing issue*.
3. Fill in the dialog and click *Create issue*.

| Field | Meaning |
|---|---|
| *Title* | Automatic from the findings unless you write one. With several issues at once, each gets its own title |
| *Criticality* | C1 not critical, C2 critical, C3 very critical |
| *Status* | *Open*, *In progress*, *Resolved*, *Closed* |
| *Responsible* | The responsible disciplines. By default those of the models the elements come from; click a discipline to add or remove it |
| *Assigned to* | One person, by initials (e.g. `ABC`). Initials used before are offered again, and with BCF Live the people of the Dalux project |
| *Description* | What must be done, and by whom |

The issue keeps the viewpoint at the time it is made: camera, section plane,
hidden elements and whether the rest of the model was ghosted. Each object
keeps its IFC GlobalId and its Revit Element ID.

Every issue notes who made it, under **Issued by** in its detail: your
initials (*File → Settings… → You*; by default your Windows user name in
capitals when it is short, e.g. `DSP`), or *Claude* for issues Claude made
through the [Claude connection](Claude-connection), with a ✦ in the list.
Issues from before version 0.3.1 show `–`.

## Working with issues

Click an issue in the list to open it. Besides the fields above it shows:

- **Findings**: the findings bundled in the issue. Show one in 3D, or take it
  out of the issue.
- **Components**: the elements with Revit ID and IFC GlobalId.
- *Update view*: save what is on screen now as the issue's view.
- **Issued by**: who made the issue, and when.
- *Remove*: delete the issue.
- *Comments on the server*: with BCF Live, load and post comments.

**Filter** at the top right of the Issues tab shows only the issues made by
one person (or by Claude), or on one day, with the count next to each.
*Showing x of y issues* above the list says a filter is on; *Show all* turns
it off. With a filter on, *Export* without ticked issues exports the issues
shown.

To merge issues: tick two or more and click *Merge into one issue*. The
first ticked issue keeps its title; findings and components are combined.

**Solved by update.** When a model is updated (*Update model…*) and no
finding of an issue is found any more, the issue is marked *Solved by
update* instead of being deleted.

## Export

*Export* at the bottom of the Issues tab exports the ticked issues, or all
when none are ticked.

| Entry | What it writes |
|---|---|
| *BCF file (.bcfzip)…* | BCF 2.1 with pictures and viewpoints, for other BCF tools |
| *Excel (.xlsx)…* | A workbook on A4 portrait: one row per issue with its fields, a picture and the objects' Revit IDs and GlobalIds, and a sheet with the model files the check is based on |

Pictures are taken of each issue's viewpoint before the export, so it takes
a moment.

### The Excel template

The workbook is made from a template: OpenCheck's standard one, or your own
with your company's name and layout.

1. *File → Settings… → Excel export → Save standard template…* saves the
   standard template.
2. Change it in Excel: logo, colours, fonts, columns and their order, page
   header and footer, paper and orientation. Save it as `.xlsx`.
3. *File → Settings… → Choose template…* and pick the file. Exports use it
   from then on; *Use the standard template* goes back.

Fields are written as `{{name}}` in a cell, in the page header or footer. A
row with an issue field (`{{issue.title}}`, `{{issue.image}}`, …) is
repeated for every issue, a row with a file field (`{{file.name}}`, …) for
every model file. *Fields a template can use* in Settings lists them all;
[excel-templates.md](https://github.com/sparboom-git/opencheck/blob/main/docs/excel-templates.md)
describes the rules. Put the repeated rows in plain cells, not in an Excel
table.

## BCF Live (Dalux)

BCF Live shares the issues directly with a BCF API 2.1 server. Dalux is the
first. Desktop only.

### Connecting

1. Issues tab → **Connect to Dalux…**.
2. Check the **Url**: the BCF address Dalux gives you, for example
   `https://node1.field.dalux.com/service/`.
3. **Authenticate** opens Dalux's login page in your browser. Log in there;
   the browser returns to OpenCheck. OpenCheck never sees your password.
4. Under **Projects**, load the list (↻) and choose the project.

The sign-in is kept for your Windows user, never in the project file. The
project file only remembers which BCF project the issues belong to.
**Advanced** (client id, client secret, login port, PKCE) is only changed if
the server owner gives you a client id for OpenCheck.

### Value mapping

The first time a project's values are loaded, pair OpenCheck's values with
the server's under **Value mapping**: each status, criticality (C1-C3), the
topic type, the phase / stage and each person used in the issues. *Automatic*
matches by name; initials also match an e-mail address that starts with them.
Click **Save mapping**. The mapping is saved in the project, so everyone who
opens it sends the same values. *Reset to automatic* forgets it.

**Responsible per discipline**: a default person per discipline. An issue
without its own assignee goes to the person of its first responsible
discipline.

### Sending and syncing

| Button | What it does |
|---|---|
| *Send changes (n)* / *Send ticked (n)* | Create a topic for every new issue and update the topics of changed issues. New topics get the viewpoint and a picture |
| *Sync* | Bring back status, assignee, title and priority of every sent issue, the project's people and statuses, and the comments of the open issue |
| *Open connection log* | Every request to the server and its answer, without passwords or tokens |
| *Stop sharing with this project* | Disconnect the project file from the BCF project |

The window shows your rights in the project. Without the right to create
topics, new issues are not sent; ask the project administrator in Dalux. See
[bcf-live.md](https://github.com/sparboom-git/opencheck/blob/main/docs/bcf-live.md).

## Tips

- Bundle findings that one person solves in one go, such as all clashes of
  one duct with the beams of a floor, in one issue.
- Use *Update view* to give the issue a clear picture before export.
- Leave out `{{issue.image}}` from your Excel template for a quick export
  without pictures.
