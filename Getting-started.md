# Getting started

**English** · [Dansk](Kom-i-gang)

## 1. Get OpenCheck

**In the browser** (quickest): open
<https://sparboom-git.github.io/opencheck/> in a recent Chrome or Edge. It
needs WebGPU. Your IFC files are opened in the browser and never uploaded.
The browser version does a little less than the desktop program and is slower
on large models.

**On Windows** (recommended for real projects):

1. Open the [Releases page](https://github.com/sparboom-git/opencheck/releases)
   and download `OpenCheck-<version>-windows-x64.zip` from the latest release.
2. Unzip it anywhere. Nothing is installed.
3. Double-click `opencheck-app.exe`.

The program is not code-signed yet, so Windows SmartScreen may say "Windows
protected your PC" the first time. Click **More info** and then **Run anyway**.

## 2. Load your models

Drop the IFC files on the window, or use *File → Add IFC models*. Each file
becomes its own model. The discipline (ARC, STR, VEN, …) is guessed from the
file name; change it on the model card if the guess is wrong.

No models at hand? The buildingSMART sample models are a good start:
`scripts/fetch-testdata.sh` in the repository downloads them.

## 3. Find your way in 3D

| Input | Action |
|---|---|
| Left drag | Orbit around the point under the cursor |
| Right or middle drag | Pan |
| Scroll | Zoom towards the cursor |
| Click / double click | Select / zoom to element |
| H, Shift+H, I | Hide, show all, isolate |
| C | Section just above the selection |
| M | Laser measure |

The full list is in the
[README](https://github.com/sparboom-git/opencheck#viewer).

## 4. Limit the check to your area (optional)

*Edit view* at the bottom of the model list: drag a rectangle in the top view
around the area you want. After *Save*, only elements touching that area are
shown and checked. *Reset view* brings everything back. The IFC files are not
changed.

## 5. Run a check

1. Open the **Check** tab.
2. Click **+ Add** and pick a ruleset, for example *Clash: between
   disciplines* or *Information: LOD DK*.
3. Click **Run check**.
4. Click a finding in the results: its two elements are shown in their models' colours and
   the rest of the model is ghosted.
5. **Accept** real problems, **Reject** the rest. Decisions are kept between
   runs.

To adapt a ruleset, open the **Ruleset Manager**. To write a new one with a
language model, use *+ Add → Download ruleset guide for AI*.

## 6. Make issues and share them

Tick findings and choose **Add to issues**. Set the criticality (C1-C3), the
responsible disciplines and who it is assigned to. In the Issues tab (in the
right panel of the Check tab), *Export* writes a BCF file or an Excel
workbook, and BCF Live sends the issues to Dalux. The illustrated report is
made in the Report tab.

## 7. Save the project

*File → Save* writes one `.opencheck` file with the IFC files, rulesets,
decisions and issues. Send it to a colleague and they see exactly what you
see.

## Next steps

The [User guide](User-guide) describes each part of the program and how to
set it up.

## Something did not work?

That is useful to know. See [Report a bug](How-to-help#report-a-bug).
