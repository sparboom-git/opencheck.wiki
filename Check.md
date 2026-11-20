# Check (rulesets)

**English** · [Dansk](Kontrol)

[User guide](User-guide) › Check

The **Check** tab runs rulesets against the loaded models: clashes,
duplicates, information requirements (LOD) and IDS files. The rulesets are on
the left, the 3D view in the middle and the results on the right.

## Adding rulesets

A new project has no rulesets.

1. Click **Add** under *Rulesets*.
2. Choose a built-in ruleset, or one of the other entries:

| Entry in *Add* | What it does |
|---|---|
| *Clash: between disciplines* | Every loaded model against the others |
| *Clash: within each model* | Each model checked on its own. Fittings, terminals and dampers joined to the duct or pipe of their own system, and coverings such as insulation, are not reported |
| *Model quality: duplicates* | Elements of one model with the same shape lying on top of each other |
| *Information: LOD DK* | Building parts must carry the information their LOD level requires |
| *Work in progress* | *Clearance: MEP near structure*, *Electrical: cable tray clearances*, *Ventilation: clearances*. Not finished: the rules may miss things or report too much |
| *Import ruleset file…* | A ruleset as a `.toml` file |
| *Import IDS…* | A buildingSMART IDS 1.0 file, checked as an information rule |
| *Download ruleset guide for AI…* | A Markdown description of the ruleset format. Give it to a language model with your requirements and import the TOML file it writes |
| *Export LOD requirements as IDS…* | The built-in information requirements at the project's level as an IDS 1.0 file for other tools |

The rulesets are saved with the project. Rulesets marked **WIP** are work in
progress; use their results with care. They are offered only with *Use
features under development* on in *File → Settings… → WIP*; see
[Settings and project files](Settings-and-project-files).

## The ruleset card

Each added ruleset has a card:

| On the card | Meaning |
|---|---|
| Tick box | Switch the ruleset on or off. Unticked rulesets do not run, but their decisions and issues are kept |
| *Runs on* | *All models*, or only the models you tick |
| *Level* | Only on information rulesets: the project's LOD level (see below) |
| *Classification* | Only on *Information: LOD DK*, with WIP on: also check the classification codes themselves against the classification system chosen next to the tick (see below) |
| *Where to look…* | Only on information rulesets: where each item of information is read from |
| *Leave out…* | Leave elements out of the check (see below). The number of active rows is shown in brackets |
| *… rules* | Unfold to see the rules with their severity and a short summary |

There is no remove button on the card. A ruleset is removed in the Ruleset
Manager, with a warning (see below).

## Leaving elements out (Leave out…)

**Leave out…** on a ruleset card opens a table in which each row leaves
elements out of the check, for example insulation, a model's furniture or
elements with a given type name. It is offered on all rulesets except the
information rulesets.

1. Click **Leave out…** on the card.
2. Click *Add row*.
3. Fill in the row from left to right:

| Column | Meaning |
|---|---|
| *Model* | The discipline whose models the row applies to, or *Any model* |
| *Category* | The kind of element, e.g. *Walls*, *Ducts*, *Coverings (insulation, ceilings)*, *All installations*, *Any category*, or *Other IFC class* |
| *Property* | Optional: *Name*, *Type*, *Material*, *System*, *Tag*, *Description*, *GlobalId*, or a property as *Set.Property*. The properties found in the models can be searched |
| *Operator* | *contains*, *is*, *is not*, *starts with* or *exists* |
| *Value* | The text to compare with (not used with *exists*) |
| *Leaves out* | How many elements with geometry in the loaded models the row leaves out |

The tick box at the start of a row switches the row off without deleting it.
The bin deletes the row. Run the check again to see the effect.

The same table is shown under each rule in the Ruleset Manager, as *Leave
out*. The rows are saved with the project and in exported `.toml` files as
`[[rule.exclude]]`.

## Running the check

1. Tick the rulesets to run.
2. Click **Run check**. A progress bar shows while it runs.
3. If a working area is set (*Edit view* in the Model tab), the line above
   the button says how many elements are checked; *Reset* removes the area.

Run the check again after changing models, rulesets or the working area.
Decisions on findings are kept between runs.

## Results

The right panel has three tabs: **Results**, **Issues** and **Pre-sort**.
Issues are described on [Issues and BCF](Issues-and-BCF).

**Results** has a tab per ruleset and *All*, with a section for each
ruleset. For clash rulesets you see:

- **Overview (discipline vs discipline)**: a matrix of findings per pair of
  disciplines.
- **Findings per pair**: the findings of each pair, grouped by the kind of
  component (walls, ducts, pipes, …). *Group by* chooses which of the two
  disciplines the groups follow.

Results are grouped by the discipline each model has in OpenCheck, not by the
ruleset.

Filters at the top: status (*Open*, *Accepted*, *Rejected*, *Issues*),
category (C1, C2, C3, *No category*), severity and rule. The count shows how
many findings pass the filters.

### Looking at a finding

1. Click a finding. Its two elements are shown in their models' colours, the rest
   of the model is ghosted, and the finding opens in a window.
2. Step through with *Next finding* and *Previous finding*.
3. Decide: **Accept** (a real problem that must be handled) or **Reject**
   (not a problem). *Reset* removes the decision.

### Acting on several findings

Tick findings with Ctrl+click or Shift+click, or tick a whole group. The bar
at the bottom then offers:

| Button | What it does |
|---|---|
| *Add to issues* / *Add as one issue (n)* | Bundle the ticked findings in one issue |
| Arrow next to it | *As n separate issues*, or *Add to an existing issue* |
| *Accept* / *Reject* | Decide all ticked findings |
| *Approve suggestions (n)* | Approve the suggested categories (see Pre-sort) |
| *Show* | Show the ticked findings in 3D |
| *Clear* | Untick all |

## C1, C2, C3 and pre-sorting

OpenCheck uses the criticality categories of the Danish practice for
consistency and clash checks:

| Category | Meaning | Approving it |
|---|---|---|
| C1 | Not critical. All noise (agreed and theoretical overlaps) is C1 | The finding is marked *not a problem* (Reject) |
| C2 | Critical: affects quality, cost, time or buildability | An issue with criticality C2 |
| C3 | Very critical: to be handled first | An issue with criticality C3 |

**Pre-sorting** marks known noise as C1 suggestions, so the noise does not
have to be gone through by hand. It is set per clash rule in the Ruleset
Manager under *Pre-sorting*:

| Setting | Meaning |
|---|---|
| *Suggest known noise as C1 after each check* | On: pre-sorting runs after every check. Off: the *Pre-sort* button on the Pre-sort tab runs it on demand |
| *Shallower overlaps are noise* | Overlaps shallower than this depth are noise (0: off) |
| *Insulation around its own pipe or duct* | Insulation clashing with the pipe or duct it covers |
| *The same element in two models* | The same element modelled in two models |
| *Penetrations at a planned opening* | At an `IfcOpeningElement`, or elements named provision for void, opening, udsparing or hulafsætning |
| *Clashes you marked as noise* | Kinds of clashes you added with *C1 pre-sort* in a finding (*Same types* or *Same classes*). *No longer noise* removes one |

The **Pre-sort** tab shows the findings with their suggestion: a tag such as
`C2 80%`, and the suggestion with its reason when you open a finding. Filter
with *With a suggestion*, *Suggested noise*, *Suggested C1* and so on. Then:

- one finding: *Approve*, or *Approve as* another category;
- the ticked findings: *Approve suggestions*;
- in bulk: *Approve* next to the counts, for example *Noise, 90 % sure or
  more*;
- *Dismiss* removes a suggestion.

Suggestions can also come from Claude Desktop through *File → Claude
connection…*. Claude suggests; you approve. See
[Claude connection](Claude-connection).

## Ruleset Manager

**Ruleset Manager** on the Check tab creates and edits rulesets and rules. It
opens as a dialog that can be moved to a window of its own.

The list on the left has three parts:

- **In this project**: the project's rulesets. *New ruleset* makes an empty
  one.
- **Built-in**: OpenCheck's rulesets, read only. *Add to project* adds one;
  *Duplicate* makes an editable copy with its own id. Work in progress
  rulesets are marked **WIP**.
- **My library**: your own rulesets, kept on your computer for use in other
  projects. *Save to library* on a project ruleset puts it there.

For a selected ruleset: *Run only this*, *Export…* (as `.toml`),
*Duplicate*, *Save to library*, and *Remove from project…*.

**Removing a ruleset** shows a warning with what will be lost: its findings
in the current results, accepted or rejected findings, categories and
suggestions, and issues made from its findings, which lose them. It cannot
be undone. Tick *I understand that this is lost* and *Remove ruleset*. To
stop running a ruleset and keep everything, untick it on its card instead.

### Editing a rule

> The clash ruleset forms are about to be redesigned, so this section is
> kept short.

| Field | Meaning |
|---|---|
| *Name* | Name of the rule |
| *Check* | *Clash*, *Clearance*, *Duplicates*, *Information*, *Free zone* or *Script* |
| *Severity* | *Critical*, *Moderate* or *Low* |
| *Tolerance* | Clash: ignore intersections up to this depth. Clearance: report pairs closer than this. Duplicates: largest offset between two copies |
| *Compare* | *Between models*, *Within a model* or *Any pair* |
| *Group A* / *Group B* | Which elements are checked against which: disciplines, IFC classes (subtypes included), excepted classes and property conditions |
| *Advanced → Rule id* | Keep it stable: decisions on findings are linked to it |

**Try the rule** shows how many elements each group matches, *Show matches
in 3D* shows them, and selecting an element in the 3D view explains why it is
in a group or not.

Free zones and script rules are described in
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md)
and [rule-scripts.md](https://github.com/sparboom-git/opencheck/blob/main/docs/rule-scripts.md).
For script rules, *Copy prompt* gives a language model what it needs, and
*Use the answer* puts its code and parameters in place.

## Information requirements (LOD)

The *Information: LOD DK* ruleset checks that building parts carry the
information their level of development requires: classification, type,
dimensions, storey and so on.

1. Add *Information: LOD DK*.
2. Set the project's level: *File → Project information level*, or *Level*
   on the ruleset card. The levels are LOD 200 DK, LOD 300 DK and LOD 325 DK.
3. If a model is at another level: ⋮ on its card in the Model tab →
   *Information level*. Models without their own level follow the project.
4. Run the check.

The results show **Information: fill rate per building part**, per IFC
file, with the share of required values filled in for each part and item,
and **Missing information per discipline** with each element and what it is
missing.

With WIP on, the tick **Classification** on the card also checks the codes
themselves against a classification system in a named edition, for now
BIMTypeCode 2022 DK: that the code is in the list, that the type id begins
with it and that it fits the element, e.g. no pipe code on a wall. The
classification code and the type id are then read only where that system
keeps them, so a CCS or CCI code alone no longer counts. The results get
**Classification: BIMTypeCode 2022 DK** and **Wrong classification per
discipline** between the two other parts. See
[Classification codes](Information-requirements-LOD#classification-codes-wip).

The same information can sit in different places in different projects
(a property, a classification, the type name, …). **Where to look…** on the
card opens a window where you choose the sources of each item, for all
building parts or for one, accept that an item is not in the models, and
see where it was found. *Apply* uses the choices from the next check on.
The full guide, with the results, the editor and the report block, is on
[Information requirements (LOD)](Information-requirements-LOD).

## IDS

1. *Add → Import IDS…* and choose an IDS 1.0 file (`.ids` or `.xml`).
2. It is stored in the project and runs as an information rule.
3. The other way: *Add → Export LOD requirements as IDS…* writes the
   built-in requirements at the project's level as an IDS file.

## Tips

- Start with *Clash: between disciplines* and *Information: LOD DK*. Add
  *Clash: within each model* when the models are stable.
- Reject is not delete: a rejected finding stays rejected in later runs.
- Turn on pre-sorting for the clash rules before the first run on a large
  project.
