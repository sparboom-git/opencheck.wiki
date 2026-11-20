# OpenCheck

**English** · [Dansk](Oversigt)

OpenCheck is an open source model checker for IFC files. It loads the models
of a project into one federated model, shows them in a 3D viewer that needs no
training, checks them for clashes and missing information, and turns what it
finds into issues, reports and BCF.

IFC is the most open format in the building industry, but checking IFC models
mostly happens in closed software. OpenCheck is an attempt to change that,
built by people who do model checking themselves.

## Start here

| I want to… | Go to |
|---|---|
| Try OpenCheck right now, without installing anything | [Browser version](https://sparboom-git.github.io/opencheck/) |
| Install it and run my first check | [[Getting started]] |
| Learn how each part works and how to set it up | [User guide](User-guide) |
| Help build it, with or without code | [[How to help]] |
| Find answers to common questions | [[FAQ]] |
| See what is planned | [Roadmap](https://github.com/sparboom-git/opencheck/blob/main/docs/ROADMAP.md) |

## What it does today

- Several IFC files (IFC2x3, IFC4, IFC4x3) in one federated model, one per
  discipline.
- 3D viewer with section plane, laser measuring, walk mode, X-ray and a model
  tree.
- **Edit view**: draw the area of the model you are responsible for; only that
  area is shown and checked.
- Rulesets for clashes, clearances, free zones and duplicates, your own
  rulesets, and script rules written by a language model.
- Information requirements after the Danish building part specification
  (LOD 200, 300 and 325 DK) and IDS 1.0. A check of the classification
  codes against BIMTypeCode 2022 DK is under development (WIP).
- Issues with criticality C1-C3, BCF 2.1 export, an illustrated report in
  Danish and BCF Live with Dalux.
- **Autorun**: scheduled checks without opening the app, with a history and a
  dashboard of new and solved findings.

The [User guide](User-guide) describes how to use and set up each part, and
the [README](https://github.com/sparboom-git/opencheck#readme) describes every
feature in detail.

## Status

OpenCheck is early but usable. Expect rough edges, and please tell us about
them: every bug report makes it better. See [[How to help]].

## License

MIT or Apache-2.0, at your option. Free to use, also commercially.

The list of codes of BIMTypeCode 2022 DK, by BIM7AA, is included unchanged
under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/).
