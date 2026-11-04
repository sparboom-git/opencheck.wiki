# User guide

**English** · [Dansk](Brugervejledning)

This guide describes how to use OpenCheck and how to set up each part of it.
It follows the program as it is now; the names of buttons, menus and tabs are
written as the program shows them.

New to OpenCheck? Start with [Getting started](Getting-started), which takes
you from download to a first check in a few minutes.

## The parts of the program

OpenCheck has a **File** menu and four tabs at the top of the window:

| Tab / menu | What it is for | Page |
|---|---|---|
| **Model** | Add IFC models, set their discipline, browse the model tree and read properties, limit the working area | [Models and the 3D view](Models-and-3D-view) |
| **Check** | Rulesets: clashes, duplicates, information requirements (LOD), IDS. Results, pre-sorting, issues | [Check (rulesets)](Check) and [Issues and BCF](Issues-and-BCF) |
| **Visual Check** | Checks that colour the model: alignment, dimensions, drain fall, storeys, rooms, levels | [Visual Check](Visual-Check) and [Documented checks](Documented-checks) |
| **Report** | The written report with revisions, exported as PDF or Word | [Reports](Reports) |
| **File → Autorun…** | Scheduled checks without opening the app, with a dashboard | [Autorun and dashboard](Autorun-and-dashboard) |
| **File → Settings…** and the project file | Your initials, Excel and Word templates, theme, the `.opencheck` file | [Settings and project files](Settings-and-project-files) |
| **File → Claude connection…** | Let Claude Desktop sort findings and make issues in the open project | [Claude connection](Claude-connection) |

The 3D view is shared by all tabs except Report. Its toolbar, navigation and
keyboard shortcuts are described on [Models and the 3D view](Models-and-3D-view).

## From models to report

A typical model check runs like this:

1. **Load the models.** *File → Add IFC models…*, the **Add models** button,
   or drop the IFC files on the window. Check that each model has the right
   discipline on its card in the Model tab.
2. **Limit the area (optional).** *Edit view* at the bottom of the model
   list, if you are only responsible for part of the building.
3. **Set the information level.** *File → Project information level*, if you
   check information requirements (LOD 200, 300 or 325 DK); see
   [Information requirements (LOD)](Information-requirements-LOD).
4. **Add rulesets and run them.** In the Check tab: *Add*, choose the
   rulesets, *Run check*.
5. **Go through the results.** Accept real problems, reject the rest. Use
   *Pre-sort* to mark known noise.
6. **Make issues.** Tick findings and choose *Add to issues*. Set
   criticality C1-C3, responsible disciplines and who it is assigned to.
7. **Run the visual checks.** In the Visual Check tab: add the checks,
   *Analyse*, look at the colours, and *Document check…* to write down the
   result with pictures.
8. **Share the issues.** As a BCF file, as an Excel workbook, or directly to
   Dalux with BCF Live.
9. **Write the report.** In the Report tab: *Create report* for the phase,
   fill in the blocks, *Issue revision…* and *Export PDF…* or *Export
   Word…*.
10. **Save the project.** *File → Save* writes one `.opencheck` file with
    everything above.

When new model versions arrive: update each model (*Update model…* on its
card), run the check again, and in the report use *Update data → new
version*.

## Desktop and browser

The guide describes the desktop program for Windows. The
[browser version](https://sparboom-git.github.io/opencheck/) has the same
tabs, but not: updating a model in place, BCF Live, autorun, the Claude
connection, dialogs in windows of their own, and your own Excel and Word
templates (the browser uses the standard ones).
