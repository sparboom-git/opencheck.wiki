# Information requirements (LOD)

**English** · [Dansk](Informationskrav-LOD)

[User guide](User-guide) › [Check (rulesets)](Check) › Information requirements (LOD)

The *Information: LOD DK* ruleset checks that the building parts in the
models carry the information their level of development requires:
classification code, type, dimensions, storey, material and so on, after
the Danish building part specification (bygningsdelsspecifikationen) at
LOD 200, 300 and 325 DK. Unlike the clash rules it looks at one element at
a time, so the result is a fill rate rather than a list of collisions.

This page is the full guide. The short version is on [Check (rulesets)](Check#information-requirements-lod).

## What is checked

The built-in standard has a list of **items** (Klassifikationskode,
Typenavn, Tykkelse, Højde, Længde, Bredde, Kote, Placering, Materiale,
Etage, …) and a list of **building parts** (walls, slabs, foundations,
doors, cable carriers, ducts, pipes, …). For every part the standard says
which items it must carry at each level. A part applies to the elements its
selectors match (IFC classes, disciplines, names, materials); an element
belongs to the first part that matches, and parts of assemblies (curtain
wall panels, the flights of a stair) follow their assembly.

An item is **present** when any of its sources has a value: a property or
quantity, an IFC attribute, the type name, a classification reference, a
material, a system, the storey or the geometry. Empty texts do not count.

Three items are read from the **geometry** rather than from a property:
*Kote*, *Centerkote* and *Placering*. The specification asks for the level
and position of the element, not for a parameter named so; OpenCheck takes
them from where the element sits in the model. Such items are marked with a
small triangle in the report.

Many exports leave the dimensions out. OpenCheck therefore measures every
element with geometry when the model loads and adds the quantity set
**Dimensions (measured by OpenCheck)** with `Length`, `Width`, `Height`,
`Thickness` and `LayerThickness` (the layers of a wall, slab or roof). The
dimension items find these, so a wall without exported base quantities still
has its thickness.

## Running the check

1. In the **Check** tab, *Add → Information: LOD DK*.
2. Set the **level** of the project on the ruleset card (*Level*) or under
   *File → Project information level*: LOD 200 DK, LOD 300 DK or LOD 325 DK.
   The default is LOD 300 DK.
3. A model at another level: ⋮ on its card in the Model tab →
   *Information level*. Models without their own level follow the project.
4. *Run check*. The levels are saved with the project.

The LOD level does not apply to IDS rules; they carry their own
requirements.

## Reading the results

The results panel of the ruleset has two parts. With the classification
codes checked there are two more between them; see
[Classification codes](#classification-codes-wip).

**Information: fill rate per building part** is the overview, split per IFC
file:

- A heading per file with the number of elements checked, the fill rate
  and a bar. Click the heading to fold the file.
- Under it, a row per building part with the number of elements, the fill
  rate and a bar. The rate is the share of required values that are there,
  over all the part's items and elements: a part whose elements carry four
  of five items reads as 80 %. Hover over the percentage for the numbers,
  including how many elements have everything.
- Under each part, a row per item with how many elements have it
  (`present/required`) and a bar. Hover over the item to see where it was
  found (*found in Pset_WallCommon.Reference* and the like) and how many
  elements per place, so a wrong parameter stands out.
- Items the project has accepted as missing show as **OK** in blue, and the
  part's bar turns blue when it would otherwise be short. The blue says: not
  filled in, but agreed.
- A click on an item opens *Where to look…* on that item and building
  part.

**Missing information per discipline** lists every element that lacks
something, by discipline and building part, with the items it is missing.
These are findings like any other: accept or reject them, select them in
3D, and *Add to issues* makes an issue that names the missing items.

## Classification codes (WIP)

The check above says whether a classification code is *there*. Whether the
code itself is right is a check of its own, switched on with the tick
**Classification** on the ruleset card. It is under development: the tick is
offered with *Use features under development* on in
*File → Settings… → WIP*, and it stays on a project that already uses it.

1. Tick *Classification* on the card of *Information: LOD DK*.
2. Choose the classification system in the list next to the tick. System
   and edition are one choice, so it is never in doubt which list the codes
   were checked against. Hover over the choice for the edition, the
   publisher, the licence and the source.
3. *Run check*. The choice is saved with the project.

OpenCheck ships one system:

| System | Edition | Publisher | Licence |
|---|---|---|---|
| BIMTypeCode 2022 DK | 2. udgave, 2023-06-30 | [BIM7AA](https://github.com/bimtypecode/bimtypecode) | [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/) |

The list of codes is the publisher's own and is included unchanged;
`BIMTypeCode-NOTICE.txt` comes with the download. Other systems, such as CCS
and CCI, are not included yet.

### What is checked in a code

Every element the information rule checks is looked at, except spaces,
zones, openings, virtual elements, annotations and grids, which carry no
type code:

- **The code is one of the list's codes** at the level elements carry, the
  third: `571` is a code, `57` is a group and `570` is neither. Codes the
  list marks *FRI* are reserved for later editions and count as not in use.
  Texts such as `N/A` are not codes.
- **The type id begins with the code**, when the element has a type id:
  `BIMTypeID` 224019 for the code 224.
- **The code fits the element's IFC class**, e.g. no pipe code on a wall and
  no wall code on a duct.

Which IFC classes a code belongs on is not in the list. That judgement is
OpenCheck's own; it is kept wide, so only a clear mismatch is reported, and
it is still being tuned. An `IfcBuildingElementProxy` is never judged on it.

### Where the code is read

Models often carry codes of several systems side by side: a wall with a
`CCSClassCode`, a `CCIClassCode` and a `BIMTypeCode`. Without a system
chosen, *Klassifikationskode* is there when any of them is. With a system
chosen, *Klassifikationskode* and *Type (-kode/-ID)* are read only where
that system keeps them:

| Item | Read from, with BIMTypeCode 2022 DK |
|---|---|
| *Klassifikationskode* | The property `BIMTypeCode` (or `BIM7AATypeCode`, as the edition before called it), otherwise a classification reference of BIMTypeCode, BIM7AA or Uniformat. Revit writes its *Assembly Code*, where the code is usually kept, as a reference to "Uniformat" |
| *Type (-kode/-ID)* | The property `BIMTypeID` (or `BIM7AATypeID`) |

A wall with a CCS code alone then lacks its classification code: its fill
rate falls and the wall is listed under *Missing information per
discipline*. The code that counts as there is the same code that is checked
against the list. *Where to look…* shows these sources as the standard's and
can change them, e.g. when a project keeps the type code in a property of
its own; the code check reads the code from the same place. Untick
*Classification* and a code of any system counts again.

### The results

The fill rates and the missing information read as described above. Between
them the results show two more parts.

**Classification: BIMTypeCode 2022 DK** is the overview, with the edition,
publisher and licence under the heading and a row per IFC file:

- the number of elements with a code, the share of those codes that are in
  order, and a bar. Hover over the percentage for the numbers;
- unfolded, *Codes read from* with the places the codes were found, and a
  line per kind of problem with the number of elements. A click on a line
  shows those elements in 3D;
- *… elements without a code of the system*. They are counted, not
  reported: that a code is missing is already in the fill rates.

| Line | Meaning |
|---|---|
| *570 · not in the list* | The code is not in the list. The finding names the group the code seems to belong to and that group's codes |
| *57 Ventilation · a group, not a code* | A main group or group; elements carry a code of the third level |
| *011 · not in use* | The list marks the code *FRI*, reserved for later editions |
| *224 · the type id begins differently* | The element's type id does not begin with its code |
| *591 Metalrør i bygninger · on Wall* | The code does not fit the element's IFC class |

**Wrong classification per discipline** lists the elements, by discipline.
They are findings of the kind *Classification*, like any other: accept or
reject them, select them in 3D, and *Add to issues* makes an issue. The
finding says what is wrong and where the code was read from.

## Adapting where items are found

Projects keep the same information in different places. A classification
code can be an `IfcClassificationReference`, a `CCSClassCode` property in
a company property set or `BIM7AATypeCode` in a `BIM7AA` set. The standard
therefore lists several **sources** for an item, and a project can change
them. *Where to look…* on the ruleset card opens the editor:

| Part of the window | What it does |
|---|---|
| **Items** (left) | The items of the standard. A pencil marks items the project has changed; a tick marks items accepted as missing |
| **Required at** | The building parts that need the item, with a column per level; the project's level is highlighted. Select a row to edit the sources for that part only; *All building parts* edits the item's own sources, which every part without its own uses |
| **Sources** | Where the item is read from: a property (with an optional property set), an IFC attribute, the type name, a classification (of any classification system, or of one you name), a material, a system, the storey or the geometry. Names are matched exactly, ignoring case, spaces and underscores; tick *Pattern* to write a regular expression instead. Several sources are alternatives: the item is present when any of them has a value |
| **Accept that the models lack the item** | A tick above *Last check*, for the selected part or for all building parts. See below |
| **Last check** | Where the item was found on how many elements in the last run |
| **Elements** (right) | *List elements* shows the elements the item is checked on, missing ones first, with the count per model. Pick one, or the element selected in 3D, to see its property sets and attributes with values; the one the item was found in is marked. *+* next to a property adds it as a source. *Show in 3D* selects and frames the element |
| **All properties** | Every property and attribute the elements of the part carry, with counts; *+* adds one as a source |
| *Apply* / *Back to standard* | *Apply* uses the sources from the next check. *Not applied yet* marks edits not yet in use. *Back to standard* removes the project's change for the item |

A typical round: run the check, open the item with the low rate, look at
*Last check* and *All properties* to see what the consultant actually
exported, add that property with *+*, *Apply*, run again.

When consultants keep the same information in different places, add each
place as a source: every model then passes, and the per-model counts in
*Elements* show when all files are covered.

The window can be minimised to a bar while you look at the model.

### Accepting that an item is not in the models

Some information is agreed not to be in the models of a project, such as a
load-bearing flag the structural engineer keeps elsewhere. Tick **Accept
that the models lack the item** in the editor, for one building part or
for all. From the next check on:

- elements without the item are no longer reported as findings;
- the fill rates count the item as in order and show it as **OK** in blue,
  so a reader sees that it was accepted, not filled in;
- the report block *Informationsniveau* says that accepted items are marked
  so, and shows them as *OK*.

Untick to require the item again.

### What is saved

The changes are saved in the project as `requirements/<standard id>.toml`,
with only the changes, so improvements to the built-in standard still reach
the project. The file can be copied to another project. Its format is in
[information-requirements.md](https://github.com/sparboom-git/opencheck/blob/main/docs/information-requirements.md).

## In the report

The block **Afsnit: Informationsniveau** puts the overview into the report,
after *Egenskaber* in new reports (see [Reports](Reports)). For every
information check of the last run it writes, in Danish:

- the facts: the standard, the level per model and the scope (elements,
  models, findings);
- a text on how the check was done, written by OpenCheck, with a line on
  accepted items and, when there are any, a line on items read from the
  geometry (marked with a triangle);
- the fill rates per IFC file and building part with every item, as bars
  and percentages, accepted items in blue;
- with the classification codes checked, a card after the fill rates: the
  system with its edition, publisher and licence, how the codes were
  checked, and per model the share of codes in order with the most frequent
  problems.

A revision freezes the checks as they were when it was made. Each check can
be left out of the block by hand.

## Command line

```text
opencheck check ARK.ifc KON.ifc --ruleset information-lod-dk.toml --level 300
```

prints the fill rate per building part, the items with the most common
places they were found, and the items accepted as missing. `export-ids`
writes the standard as an IDS file; see [Check (rulesets)](Check#ids).

```text
opencheck classifications
opencheck check ARK.ifc VVS.ifc --ruleset information-lod-dk.toml --classification bimtypecode-2022-dk
```

The first lists the classification systems with their editions. The second
also checks the codes against one, and prints the codes in order and the
problems per model.

## Tips

- Set the level before the first run; the rates change with it.
- Choose the classification system before reading the rate of
  *Klassifikationskode*: with a system chosen, codes of other systems no
  longer count.
- Look at *Last check* before adding sources: an item found on 0 of 243
  elements usually means a property with another name, not missing data.
- Accept, rather than ignore, what the project has agreed to leave out, so
  the report shows the agreement.
- Make issues from *Missing information per discipline* only when someone
  has to act; the overview in the report documents the state on its own.
