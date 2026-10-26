# How to help

**English** · [Dansk](Bidrag)

OpenCheck is built by people who check models for a living. You do not have
to be a programmer to help: knowing what a good clash check looks like is
worth as much as code. This page shows the ways in, from the smallest to the
largest.

- [Use it and tell us what you think](#use-it-and-tell-us-what-you-think)
- [Report a bug](#report-a-bug)
- [Suggest a feature](#suggest-a-feature)
- [Share rulesets and requirements](#share-rulesets-and-requirements)
- [Build a feature with Claude Code](#build-a-feature-with-claude-code)
- [Build without an AI assistant](#build-without-an-ai-assistant)
- [Ground rules for changes](#ground-rules-for-changes)
- [Where to start](#where-to-start)

## Use it and tell us what you think

The most valuable thing right now is OpenCheck meeting real projects. Load
the models from a project you know well, run the checks you would normally
run, and compare with what you are used to. Then open an
[issue](https://github.com/sparboom-git/opencheck/issues) and tell us:

- what worked,
- what was missing,
- what felt clumsy or slow.

Short and honest is perfect.

## Report a bug

Open a [new issue](https://github.com/sparboom-git/opencheck/issues/new) and
include:

1. **What you did**, step by step.
2. **What you expected** and **what happened** instead.
3. **Version** (the release you downloaded, or "browser") and Windows version.
4. **The model**, if it is about loading or geometry: IFC schema, size, which
   program exported it (e.g. Revit 2025), and a screenshot.

Never attach a client's model without permission. A small test file that
shows the same problem is best. If you cannot share the model, describe the
element (IFC class, how it was modelled) instead.

For crashes: run `opencheck.exe info yourmodel.ifc` in a terminal and paste
the output.

## Suggest a feature

Open an issue that starts with **"Feature:"** and describe the situation
before the solution: what you are trying to do on a project and why the
current way is in the way. "When I check ventilation against structure I
have to …" tells us more than "add a button for …".

Have a look at the
[roadmap](https://github.com/sparboom-git/opencheck/blob/main/docs/ROADMAP.md)
first; it may already be planned, and then a comment with your use case
helps us get it right.

## Share rulesets and requirements

Rulesets are small TOML files. If you have made one that works on your
projects (clearances for a type of installation, a company's information
requirements, an IDS file), share it:

1. In the Ruleset Manager, choose *Export…* on the ruleset.
2. Open an issue with **"Ruleset:"** in the title, attach the file and
   describe what it checks and where the numbers come from (a standard, a
   client's requirements, company practice).

The format is described in
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md),
and *+ Add → Download ruleset guide for AI* gives you a guide a language
model can use to write rulesets for you.

## Build a feature with Claude Code

Most of OpenCheck has been written together with
[Claude Code](https://claude.com/claude-code), and that is the easiest way in
for people who know the building industry better than they know Rust. If you
have a Claude licence, this is a good use of your tokens.

### One-time setup (about 30 minutes)

1. **Install the tools**
   - [Git](https://git-scm.com/downloads)
   - [Rust](https://rustup.rs) (accept the defaults)
   - On Windows, Rust needs a C toolchain: either
     [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
     with "Desktop development with C++" (MSVC), or the GNU toolchain with a
     MinGW-w64 installation such as [WinLibs](https://winlibs.com) on `PATH`.
   - [Claude Code](https://claude.com/claude-code), in the terminal or the
     desktop app.
2. **Fork the repository**: on
   [github.com/sparboom-git/opencheck](https://github.com/sparboom-git/opencheck)
   click **Fork**. You get your own copy to work in.
3. **Clone your fork** to a folder that is not synced by OneDrive or similar
   (the build folder gets large and sync tools slow it down):
   ```sh
   git clone https://github.com/<your-user>/opencheck.git
   cd opencheck
   ```
4. **Build and run it once**, so you know your setup works:
   ```sh
   cargo run --release -p opencheck-app
   ```
   The first build takes a few minutes.

You can also ask Claude Code to do steps 3 and 4 for you, and to help when
something fails to install.

### Working on a change

1. **Pick one thing.** An issue, something from [Where to start](#where-to-start),
   or something that annoys you in daily use. Comment on the issue that you
   are working on it, so two people do not build the same thing.
2. **Make a branch**:
   ```sh
   git checkout -b my-feature
   ```
3. **Start Claude Code in the folder** and give it the context first. A good
   first message:
   > Read README.md, docs/ROADMAP.md and the code around \<the area\>. I want
   > to \<what you want and why\>. Explain how it works today and suggest how
   > to build it before you change anything.
4. **Let it plan, then build in small steps.** Ask it to explain the plan in
   plain words; you are the domain expert, so correct it when the plan does
   not match how checking is done in practice.
5. **Try it yourself** in the app, on a real model. You know what right looks
   like; Claude does not.
6. **Run the same checks as the CI** before you send it (Claude Code can run
   them for you):
   ```sh
   cargo fmt --all
   cargo clippy --workspace --all-targets -- -D warnings
   cargo test --workspace
   ```
7. **Commit and push to your fork**, then open a **pull request** against
   `main` on GitHub. Describe what it does, why, and how you tested it. A
   screenshot or a short clip helps a lot.

The project owner reviews every pull request before it is merged. Expect
questions and small change requests; that is normal and not a rejection.

### Tips for working with Claude Code on OpenCheck

- Keep each pull request to one feature or fix. Small changes are reviewed
  fast; large ones wait.
- Ask Claude to match the style of the surrounding code and to update the
  README or the docs when behaviour changes.
- If Claude gets stuck going in circles, stop, describe the problem again in
  your own words, or start a fresh session with a narrower task.
- Do not let it add new dependencies without asking why; mention them in the
  pull request.

## Build without an AI assistant

Everything above applies; skip the Claude Code parts. The workspace has three
crates:

| Crate | Purpose |
|---|---|
| `opencheck-core` | IFC loading (through ifc-lite), the element model, federation, rulesets and the check engine, IDS, BCF, project files |
| `opencheck-cli` | The `opencheck` command line tool |
| `opencheck-app` | The desktop and browser app: egui + wgpu viewer, checking, issues, reports, BCF Live |

The browser version is built with [Trunk](https://trunkrs.dev); see
[Building](https://github.com/sparboom-git/opencheck#building) in the README.

## Ground rules for changes

- **English** in code, comments, the user interface and docs. Discussion in
  issues can be in Danish or English.
- **`opencheck-core` stays free of file system and thread APIs**, so the same
  code runs in the browser. Platform work goes through `platform.rs` in the
  app.
- **IFC files are never changed** by OpenCheck, and project files keep them
  byte for byte.
- **Tests** for new rules and checks in `opencheck-core`.
- **Licence**: by sending a pull request you agree that your contribution is
  dual licensed under MIT and Apache-2.0, like the rest of the project.

## Where to start

Good first tasks, roughly from easy to harder. Comment on the matching issue
(or open one) before you start.

- **Try OpenCheck on a real project** and report what you find. No code.
- **A ruleset** for a check you do often, shared as described above.
- **Small viewer improvements**: a shortcut you miss, a clearer tooltip, a
  setting that should be remembered.
- **Model QA rules**: elements without a storey, missing storeys, empty
  property sets (on the roadmap as "more rule types").
- **Model update report**: what was added, removed and changed between two
  revisions of a model.
- **BCF import**: open topics from a BCF file in the viewer.

Issues labelled
[`good first issue`](https://github.com/sparboom-git/opencheck/labels/good%20first%20issue)
are picked out as a good place to begin.

---

Questions? Open an issue. There are no stupid questions; if something on
this page was unclear, that is a bug in the page.
