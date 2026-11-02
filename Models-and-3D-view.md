# Models and the 3D view

**English** · [Dansk](Modeller-og-3D-visning)

[User guide](User-guide) › Models and the 3D view

The **Model** tab holds the models of the project: the model list and the
model tree on the left, the 3D view in the middle and the properties of the
selected element on the right.

## Adding models

1. Use *File → Add IFC models…*, the **Add models** button at the top right,
   or drop the IFC files on the window. IFC2x3, IFC4 and IFC4x3 can be
   mixed.
2. Each file becomes its own model with a card in the list under **Models**.
3. Check the **discipline** in the drop-down on each card. It is guessed from
   the file name (for example `ARK`, `KON` or `K`, `VVS`, `VENT`, `EL`, also
   with a `Z` in front as in `ZEL`) and otherwise from the element classes in
   the model.

The discipline matters: clash results are grouped by discipline, rulesets and
visual checks choose models by discipline, and issues get their responsible
disciplines from it.

| Discipline | Code |
|---|---|
| Architectural | ARC |
| Structural | STR |
| Ventilation | VEN |
| Plumbing | PLU |
| Electrical | ELE |
| Sprinkler | SPR |
| Landscape | LAN |
| Infrastructure | INF |
| Unknown | UNK |

### The model card

| On the card | What it does |
|---|---|
| Eye | Hide or show the whole model |
| Colour dot | The model's colour: its name in the model tree, its elements in clashes, and its discipline in the results. Click to choose another; it is kept in the project |
| Discipline drop-down | Set the discipline |
| `rev … · … · … elements` | Revision in the project, date and number of elements; hover for when it was last updated |
| ↻ / *Update model…* | Load a newer version of the same IFC file. The checks run again, and issues whose clashes are gone are marked **Solved by update** instead of being deleted (desktop only) |
| ⋮ → *Information level* | The LOD level for this model, or *Same as project*. See [Check](Check#information-requirements-lod) |
| × / *Remove model* | Remove the model from the project |

## Model tree and properties

**Model tree** shows the spatial structure of each model: project, site,
building, storeys and the elements in them, grouped by class. The search
field finds elements by name, class or GlobalId.

Right-click a storey, a class (for example all beams on a storey) or an
element in the tree: *Isolate (hide everything else)*, *Hide*, *Show*,
*Select* or *Zoom to*.

**Properties** on the right shows the selected element: name, class,
GlobalId, predefined type, object type, description, tag, type, storey,
model and discipline, followed by its property sets, quantities,
classifications, materials and systems. Click a value to copy it. With
several elements selected, the panel lists them; click one to show it alone.
On the Check and Visual Check tabs the properties open in a window from the
toolbar button *Properties of the selected element*.

## Navigation

| Input | Action |
|---|---|
| Left drag | Orbit around the point under the cursor |
| Right or middle drag | Pan |
| Scroll | Zoom towards the cursor |
| Click / Ctrl+click | Select / add to selection |
| Double click | Zoom to element |
| F, Home | Zoom to selection, zoom to everything |
| W A S D (or arrow keys), Q E | Move, down / up (Shift = faster) |
| Esc | Stop walking or measuring, clear the selection, or show everything |

## Keyboard shortcuts

| Key | Action |
|---|---|
| H | Hide selection |
| Shift+H | Show everything |
| I | Isolate selection |
| X | X-ray (with findings shown: ghost the rest of the model around them, or show it again) |
| C | Section just above the selection |
| P | Parallel view: no perspective |
| M | Laser measure |
| Delete | Remove the measurements (while measuring) |
| K | Clash markers (after a check) |
| Ctrl+N, Ctrl+O, Ctrl+S, Ctrl+Shift+S | New, open, save, save as project |
| F12 | Frame time and display scale in the status bar |

The same list, in short, is shown in the properties panel when nothing is
selected.

## The 3D toolbar

The toolbar sits in the 3D view. From left to right:

| Button | What it does |
|---|---|
| House | *Fit everything in view (Home)* |
| Corners | *Zoom to selection (F)* |
| Parallel view | No perspective, as an elevation or a plan (P). The arrow next to it gives the fixed views: *Top (plan)*, *Front, from the south*, *Back, from the north*, *Left, from the west*, *Right, from the east*. Side views are always parallel |
| Isolate | *Isolate selection (I)* |
| Eye with a line | *Hide selection (H)* |
| Eye | *Show everything (Shift+H)* |
| X-ray | *X-ray (X)*: everything see-through. With findings shown, a click gives a choice for the rest of the model: *Shown*, *Ghosted* (faint and grey) or *Hidden* (only the findings' elements are drawn). Pictures for issues and exports are always ghosted |
| Scissors | *Section: cut just above the selected object (C)* |
| Ruler | *Measure (M)* |
| Half square | *Show spaces*: show or hide the rooms (`IfcSpace`) |
| Person | *Walk* |
| Crosshair | Clash markers (K), after a check |
| List | *Properties of the selected element* (Check and Visual Check tabs) |

### Section

1. Select an element and press **C** (or the scissors). The model is cut just
   above it.
2. Drag the scissors handle to move the section up and down. Double-click it
   to remove the section.
3. For a vertical section, right-click a face in the 3D view, for example a
   wall, and choose *Section parallel to this face*. Drag the scissors to
   move it along the plane's normal.

### Measure

1. Press **M**. The laser works like a handheld laser distance meter: it
   sits on the surface under the cursor and measures straight out from it to
   the next surface. The reading follows the cursor.
2. Click to keep a reading.
3. Ctrl+click two points to measure from point to point. The points snap to
   corners and edges.
4. **Delete** removes the readings; **Esc** or **M** stops measuring.

### Walk

1. Click the person button.
2. Click a floor to stand there.
3. Walk at eye height with W A S D (Shift = faster), drag to look around,
   scroll to step, Ctrl+click a floor to move there. **Esc** stops.

### Storey filter

With models loaded, the drop-down at the top left of the 3D view shows one
storey at a time, or *All storeys*.

### Clash markers

After a check, **K** (or the crosshair button) shows a circle at each clash
nearby: within 15 m of the eye when walking, otherwise of the point you look
at. The colour is the category (C3 red, C2 orange, C1 grey); a tick or a flag
means decided or in an issue. Hover for the clash, click to open it in a
window with the same actions as in the Check tab. Right-click the button to
choose which clashes (the Check tab's filters) and the distance.
*Only the ticked findings* shows markers only for the findings ticked in the
Check tab's list, at any distance. Ctrl+click (or Shift+click) markers to
pick several clashes: they get a crosshair, and *n picked in 3D* in the
finding window and under the Check tab's list accepts, rejects or makes one
issue of them all at once. The ticks in the list stay as they are, so the
clashes you look at stay in view; decided ones show it on their marker. A
plain click on a marker opens that one clash and starts the picks over;
clicking an element shows its properties.

### Right-click in the 3D view

The context menu has the clash markers and their distance, the finding
window, the properties window, *Zoom to selection*, *Section above
selection*, *Section parallel to this face*, *Isolate*, *Hide* and *Show all*.

## Working area (Edit view)

Limit what is shown and checked to the part of the building you are
responsible for. The IFC files are not changed.

1. Click **Edit view** at the bottom of the model list. The view turns to a
   **Top view**.
2. Drag a rectangle around the area to keep. Drag inside it to move it,
   drag its edges to resize it, or draw a new one.
3. Optional: *Align to element* and click an element, for example a wall.
   The view and the rectangle turn along it.
4. Optional: switch to **Side view** to limit the heights. Drag the bottom
   and top lines (they snap to the storeys), or choose *From* one storey *to*
   another.
5. *Save*. Only elements touching the area are shown and checked; the
   model list shows how many.

*Reset view* shows and checks everything again. *Clear* removes the
rectangle while editing, *Cancel* (or Esc) leaves without changes. The Check
tab shows the working area above *Run check*, with its own *Reset*.

## Tips

- Set the disciplines before the first check. Changing them later changes
  the grouping of results.
- Hidden elements and elements outside the working area are left out of the
  visual checks as well.
- *File → Theme* switches between the light design (Grafit) and a dark one.
