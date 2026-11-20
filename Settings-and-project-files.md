# Settings and project files

**English** · [Dansk](Indstillinger-og-projektfiler)

[User guide](User-guide) › Settings and project files

## File → Settings…

The settings are kept for your user on this computer
(`%APPDATA%\OpenCheck\settings.json`), not in the project.

| Section | Setting | Meaning |
|---|---|---|
| *Excel export* | *Template* | The template the Excel export of issues uses: *Standard (built in)* or your own file |
| | *Choose template…* | Choose your own `.xlsx` template |
| | *Use the standard template* | Go back to the built-in one |
| | *Save standard template…* | Save the built-in template to change in Excel |
| | *Fields a template can use* | The list of `{{…}}` fields |
| *Reports* | *Template* | The Word template of the reports: *Standard (built in)* or your own file |
| | *Choose template…* | Choose your own `.docx` or `.dotx` template |
| | *Use the standard template* | Go back to the built-in one |
| | *Save standard template…* | Save the built-in template to change in Word |
| | *Fields a template can use* | The list of `{{…}}` fields |
| *WIP* | *Use features under development* | Offers the features that are still being developed: the clearance rulesets under *Work in progress*, the check of classification codes on *Information: LOD DK*, the visual checks of dimensions in pipe and duct systems and of the fall of drain pipes, and Revit files. Off until you switch it on. They can be incomplete and give wrong results. Switching it off takes nothing out of a project |

A template file that is no longer there is shown in red; choose another.
In the browser version the standard templates are always used.

How to make the templates: [Issues and BCF](Issues-and-BCF#the-excel-template)
and [Reports](Reports#the-word-template).

## Your initials

*File → Settings… → You → Initials* are written as *Issued by* on the issues
you make. Until you write your own, OpenCheck uses your Windows user name in
capitals when it is 1–5 letters or digits (e.g. `DSP`). The initials are
kept with the app settings, not in the project.

## Other settings in the File menu

| Menu item | Meaning |
|---|---|
| *Project information level* | The LOD level of the information checks, for the whole project. Saved in the project |
| *Theme* | *Light (Grafit)* or *Dark*. The 3D view keeps its background in both |
| *Autorun…* | See [Autorun and dashboard](Autorun-and-dashboard) |
| *Claude connection…* | Let Claude Desktop sort findings and, if allowed, make issues. Off by default. See [Claude connection](Claude-connection) |

## Dialogs

The larger dialogs (Ruleset Manager, Where to look, BCF Live, Settings,
Autorun) open within the screen, can be made smaller and scroll what does not
fit. On the desktop, the button next to a dialog's close button opens it in a
window of its own, which can be moved outside OpenCheck, for example to a
second screen. *Back into OpenCheck* puts it back. The choice is remembered.

## The project file (.opencheck)

*File → Save* (Ctrl+S) writes the whole project as one `.opencheck` file.
*Save as…* (Ctrl+Shift+S) saves a copy under a new name, *Open project…*
(Ctrl+O) opens one, and *New project* (Ctrl+N) starts over. You can also
drop an `.opencheck` file on the window.

The file is a ZIP archive with:

- the IFC files, byte for byte as imported;
- the rulesets, IDS files, adapted information requirements and the
  classification system chosen;
- the decisions on findings, suggested categories and pre-sorting;
- the working area and the view;
- the visual checks and the documented checks with their pictures;
- the issues and the reports with all revisions;
- the autorun configuration and the BCF Live value mapping.

Send the file to a colleague and they see exactly what you see. Projects move
freely between the desktop program and the browser version.

Not in the project file: sign-ins to BCF servers (kept per user), your
settings and templates, and your ruleset library.

The format is described in
[file-format.md](https://github.com/sparboom-git/opencheck/blob/main/docs/file-format.md).
