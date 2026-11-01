# Visual Check

**English** · [Dansk](Visuel-kontrol)

[User guide](User-guide) › Visual Check

The **Visual Check** tab colours the model, so a pattern, or a break in it,
shows at a glance, and lists the problems. The checks are on the left with
their settings, the results on the right.

## Using a visual check

1. Click **Add** under *Visual checks* and choose a check. Each check is added
   on its own, since it does not always make sense to run them all.
2. Set it up (see each check below). *Models* chooses the disciplines whose
   models are looked at. If no model of those disciplines is loaded, set the
   discipline in the Model tab.
3. Choose *Selection*: *All elements in these models*, or *Selected elements
   only*.
4. Click **Analyse**. The model is coloured.
5. Read the result on the right: the problems first, then the colours. Click
   a problem or a colour to select and zoom to the elements.
6. Optional: *Document check…* to write down the result. See
   [Documented checks](Documented-checks).

| Setting | Meaning |
|---|---|
| *Name* | Name of the check, as shown in the list and the report |
| *Run with autorun* | The check also runs with [autorun](Autorun-and-dashboard); its problems become findings |
| *Keep the colours on the other tabs* | Otherwise the colours are only shown on the Visual Check tab |
| *Show the other elements normally* | Otherwise elements the check does not colour are ghosted, so the colours stand out |
| *Clear colours* | Remove the colours |

Hidden elements and elements outside the working area are left out, so a
working area limits a check to part of the building. When the settings are
changed after an analysis, the panel says so: analyse again.

## Alignment of walls and columns

Checks that structural walls and columns stand in line from storey to
storey.

| Colour | Meaning |
|---|---|
| Same colour | In line with each other, within the tolerance |
| Red | Out of line: a wall or column stands above or below, but it is in line with none of them |
| Grey | Nothing above or below to line up with |

| Setting | Default | Meaning |
|---|---|---|
| *Models* | Structural | The disciplines whose models are looked at |
| *Elements* | Walls, Columns | Walls are compared with walls, columns with columns |
| *Check alignment* | *Centerline alignment* | *Centerline alignment*: walls by their centre lines, columns by their centre points. *Face alignment*: a thinner wall flush with one face of the wall below counts as in line |
| *Tolerance* | 0 mm | Largest offset that is still in line. Keep it small (0-3 mm) to catch small shifts |

Curved walls are measured by their enclosing rectangle, so two curved walls
of different length on the same curve can show as out of line.

## Dimensions in pipe and duct systems

A system usually starts large at the shaft or the air handling unit and gets
smaller towards the consumers. The check colours each kind of system in its
own muted colour and marks in red a pipe or duct larger than the piece
before it, seen from the start of the system, for example Ø160 after Ø125.

| Setting | Default | Meaning |
|---|---|---|
| *Models* | Ventilation, Plumbing, Sprinkler | The disciplines whose models are looked at |
| *Elements* | Pipes, Ducts | What is measured |
| *Tolerance* | 5 % | Larger than this counts as a jump, so rounding gives no false problems |
| *Connections* | 10 mm | Loose elements meeting within this are connected |

How it works:

- Elements with connected ports (`IfcRelConnectsPorts`) are connected by
  their ports; loose elements where their ends meet.
- A system starts at its equipment (air handling unit, fan, pump, …) or,
  without equipment, at its largest pieces.
- Round pieces are compared by diameter, rectangular ducts by area, so
  400×200 to 300×300 is no jump.
- Where the direction is not clear, a piece smaller than the pieces on both
  sides of it is marked.

## Fall of drain pipes

Colours the drain pipes by their fall and marks pipes lying flat or falling
the wrong way. Other pipes, which may well rise, are left out.

| Colour | Meaning |
|---|---|
| Green | Enough fall in the right direction |
| Yellow | The right direction, but less fall than required |
| Red | Flat, or falling the wrong way |
| Grey | Stacks (steeper than 45°) and fittings |

| Setting | Default | Meaning |
|---|---|---|
| *Models* | Plumbing, Ventilation | The disciplines whose models are looked at |
| *Least fall* | 10 ‰ | For all sizes, unless a limit by pipe size fits |
| *Limit by pipe size* | none | A different least fall for pipes up to an outer diameter, e.g. up to 110 mm at least 20 ‰ |
| *Tolerance* | 0.5 ‰ | Less fall than this is flat |
| *Connections* | 10 mm | Loose pipes meeting within this are connected |
| *Drain systems* | afløb, spildevand, regnvand, kloak, dræn, sanitary, drain, waste, sewage, storm, soil | Systems whose name or kind holds one of these words are drains |

The panel lists the pipe systems of the models as the check sees them. Tick
or untick a system to set it by hand. Set the least fall to the project's
rules (DS 432 and your own practice).

Direction: drains run down to their outlet, so the pipe must fall towards
the lowest point of the connected drain pipes. A pipe connected to no other
drain pipe is judged by the size of its fall only.

## Storeys

Finds elements standing on another storey than the one they belong to, such
as a wall on the 4th floor contained in the ground floor.

| Colour | Meaning |
|---|---|
| A muted colour per storey | On its own storey |
| Red | Standing on another storey; the text says which |
| Purple | Belongs to no storey |

| Setting | Default | Meaning |
|---|---|---|
| *Models* | All disciplines | The disciplines whose models are looked at |
| *Tolerance* | 500 mm | How far an element may reach below its storey, so slabs, floor build-ups and beams under the deck give no false problems |
| *May stand anywhere* | | IFC classes not judged, e.g. `IfcBeam` when beams are modelled on the storey above |

An element is judged by its underside, also when it goes through several
storeys (columns, stacks, stairs).

## Rooms

Checks that there is a room (`IfcSpace`) wherever walls enclose a place.

| Colour | Meaning |
|---|---|
| Green | Rooms |
| Grey | Walls, doors, windows, columns |
| Red | The walls around an area without a room |

| Setting | Default | Meaning |
|---|---|---|
| *Models with the rooms* | Architectural | Where the rooms and storeys come from |
| *Models with the walls* | Architectural, Structural | Where the walls, doors, windows and columns come from |
| *Cut* | 1200 mm | Height above each storey's floor where the walls are cut |
| *Areas without a room* | 1 m², 1200 mm | Smallest area reported (smaller ones are shafts and cavities), and the width below which openings close the walls, for doors and windows without geometry |

Results: a problem per area without a room with its size and storey (a click
selects its walls), and a table of rooms and areas without a room per
storey.

**Plans.** Under *Plans* there is a button per storey. It shows the storey in
plan: the model cut at the same height above the floor and seen from
straight above. The rooms' numbers (Name) and names (LongName) are written
in the rooms where they fit. *3D* goes back to the whole model.

## Levels

Checks that the models agree on the levels: one name and one height per
level.

| Setting | Default | Meaning |
|---|---|---|
| *Models* | All disciplines | The models compared |
| *Tolerance* | 10 mm | Storeys this close are one level |
| *Master model* | None | The model the others are held against. *None*: the models are compared with each other |

- **Without a master model**, a level whose storeys have different names
  (case, spaces, dots and dashes do not count), and a name used at different
  heights, are problems.
- **With a master model**, each storey of the other models is held against
  the master: it is wrong when the master has the name at another height, a
  storey at its height by another name, or neither.

Results: a table with a row per level and a column per model, and in the 3D
view each storey drawn as a rectangle around the building at its height, a
colour per model, red where something is wrong. No element is coloured.

## Tips

- Use a working area to check one part of the building at a time on large
  models.
- The pipe and duct checks need the systems to be connected: by ports, or
  by ends meeting within the connection tolerance. The result says how many
  connections came from each.
- More detail on how each check measures:
  [visual-checking.md](https://github.com/sparboom-git/opencheck/blob/main/docs/visual-checking.md).
