# Documented checks

**English** · [Dansk](Dokumenterede-kontroller)

[User guide](User-guide) › Documented checks

A visual check leaves no findings to accept or reject. To show that the
models were checked, and how, a visual check can be **documented**: written
down as done, with a result, a description and pictures of the view. The
documented checks go into the report.

## Documenting a check

1. On the Visual Check tab, run the check with **Analyse**.
2. Turn and zoom the 3D view to show what matters.
3. Click **Document check…** in the result panel on the right. The dialog
   opens with a first picture of the view already taken.
4. Fill in the fields (see the table).
5. Add more pictures: turn the view and click *Add picture of the view*.
   For large models, take a picture from each side or of each storey.
6. Click **Save**.

| Field | Meaning |
|---|---|
| *Title* | The heading in the report. The check's name by default |
| *Result* | A traffic light: **Approved** (green), **Approved with remarks** (orange) or **Not approved** (red). Approved by default when the check found no problems, otherwise Approved with remarks |
| *Checked by* | Who did the check. Taken from the report's author by default |
| *What the check does* | Written by OpenCheck from the check's settings, in Danish, since it goes into the report. Change it if you like |
| *What was checked, and how* | Your own words, e.g. "seen from all four sides; the red walls on level 3 are in issue #12". Blank lines start a new paragraph |
| *Show the colours in the report* | Show the colour legend in the report. Leave it out when the pictures say enough. Off by default for checks with a table (rooms, levels) |
| *Colours* | The colours of the analysis and how many elements had each |
| *Pictures* | The pictures of the view. *Remove* takes one out |

The record also keeps the models with their versions. No elements are kept:
a check of all columns is about the columns, not each of them. Problems
found are made issues as usual, in the Check tab or as a reference in the
text.

## The list of documented checks

The documented checks are listed under **Documented checks** on the Visual
Check tab, with their result colour and the number of pictures. Click one to
open it again and change it. *Delete…* and then *Delete for good* removes it;
*Keep it* cancels.

The documented checks are saved in the project file.

## In the report

A report's section *Afsnit: Visuelle kontroller* shows the documented checks
of the revision: title, result, what the check does, how it was done, the
colours (one short line, at most 16 of them) and the pictures.

1. Document the checks on the Visual Check tab.
2. In the Report tab, use *Update data → new revision* (or renew the data of
   the draft revision). A revision freezes the documented checks as they are
   at that moment.
3. In the *Visuelle kontroller* block, untick a check to leave it out of the
   report.

See [Reports](Reports).

## Tips

- Take the pictures with the colours on and the rest ghosted: that is what
  the reader needs to see.
- Use the result colour honestly: *Approved with remarks* with a short text
  is often more useful than a red light without one.
