# Architecture

**English** · [Dansk](Arkitektur)

How OpenCheck is built, what it does with your files, and what leaves your
computer (nothing, unless you switch a connection on). The page follows the
code as of version 0.2; the [README](https://github.com/sparboom-git/opencheck#readme)
describes the features, this page describes the machinery behind them.

- [One program, three crates](#one-program-three-crates)
- [From IFC file to finding](#from-ifc-file-to-finding)
- [The core crate](#the-core-crate)
- [The application](#the-application)
- [The command line tool](#the-command-line-tool)
- [What is stored where](#what-is-stored-where)
- [Security and privacy](#security-and-privacy)

## One program, three crates

OpenCheck is written in Rust as one Cargo workspace with three crates:

| Crate | What it is |
|---|---|
| `opencheck-core` | A library with no user interface: IFC loading, the element and property model, the federation, rulesets and the check engine, visual checks, triage, information requirements, classification systems and IDS, BCF data and files, the project file, autorun runs and the dashboard |
| `opencheck-app` | The program you run: the 3D viewer and every panel and dialog, on the desktop and compiled to WebAssembly for the browser |
| `opencheck-cli` | `opencheck.exe`: inspects models and runs checks from the command line, runs autorun on a schedule, and is the MCP server Claude Desktop starts |

The core crate knows nothing about windows, threads or files on disk beyond
reading and writing them when asked. Everything the app and the CLI do with
models goes through it, so a check gives the same findings whether it runs
in the viewer, from the command line or by autorun.

IFC parsing and tessellation come from [ifc-lite](https://github.com/LTplus-AG/ifc-lite).
OpenCheck wraps them in its own types in `loader.rs`, so the rest of the code
never sees the ifc-lite API and ifc-lite can be replaced or upgraded in one
place.

## From IFC file to finding

```text
IFC file  ──load_ifc_file──▶  IfcModel  ──┐
IFC file  ──load_ifc_file──▶  IfcModel  ──┼──▶  Federation  ──run_check──▶  CheckReport
IFC file  ──load_ifc_file──▶  IfcModel  ──┘        │                            │
                                                   ▼                            ▼
                                              3D viewer                 decisions, triage,
                                                                        issues, report, BCF
```

1. **Loading.** Each IFC file becomes an `IfcModel`: a list of elements with
   their attributes, property sets (own and inherited from the type),
   classifications, materials, systems and ports, the spatial structure
   (project, site, building, storeys) and one triangle mesh per element.
   The model keeps its own coordinate frame plus a transform to the world.
2. **Federation.** Several models are placed in one shared frame. The
   federation shifts everything so the first model's origin is at zero,
   which keeps the single-precision geometry accurate far from the IFC
   origin. Each model has a discipline (guessed from the file name) and can
   be switched on and off.
3. **Checking.** A ruleset (TOML) names rules: clash, clearance, duplicates,
   free zone, script, or information. A rule has two selectors, A and B,
   that pick elements by discipline, IFC class, name and property. The
   engine prepares the selected elements once (world-space triangles with a
   bounding box per triangle), finds the candidate pairs with a sweep over
   the x axis, and tests each pair in parallel with rayon. Every finding
   gets a stable id derived from the ruleset, the rule and the two
   GlobalIds, so a decision on a finding survives rerunning the check and
   updating a model.
4. **Afterwards.** The report is what the Check tab shows. The reviewer's
   decisions (accepted, rejected), the suggested categories from
   pre-sorting or Claude, the issues made from findings, and the issues'
   viewpoints are kept with the project, and from there turned into a BCF
   file, an HTML report or topics on a BCF server.

## The core crate

**Model** (`loader.rs`, `model.rs`, `properties.rs`, `spatial.rs`,
`federation.rs`, `geometry.rs`). The loader walks the IFC entities once,
reads the relationships (containment, aggregation, type, property sets,
materials, systems, ports) and asks ifc-lite for the meshes. Ports are fitted
to the geometry; when they do not fit, the system checks fall back to where
the elements' ends meet.

**Checking** (`check/`). `ruleset.rs` is the TOML format with strict parsing
(unknown fields are errors) and validation. `engine.rs` runs the geometric
rules; `geom.rs` holds the primitives (triangle intersection, closest point,
point in solid); `freezone.rs` measures the room an element needs along its
run; `script.rs` embeds the Rhai scripting language for rules no type
covers; `information.rs` and `ids.rs` check that elements carry the
information their level of development or an IDS file requires, and
`ids_export.rs` writes the built-in standard as IDS. The built-in rulesets
and the Danish LOD standard are TOML files compiled into the library.

**Visual checks** (`visual/`). Alignment of walls and columns, dimensions
along pipe and duct systems, fall of drain pipes and storeys. They colour
elements instead of pairing them, and work on a network built from the
ports (`network.rs`).

**Triage** (`triage.rs`). C402 categories (C1, C2, C3), groups of alike
findings, the fixed pre-sorting rules for known noise, and the project's
triage file with the reviewer's corrections.

**Files** (`project.rs`, `bcf_file.rs`, `bcf.rs`, `autorun.rs`). The
`.opencheck` project file is a ZIP archive with the IFC files unchanged and
JSON, TOML and IDS next to them, written to a temporary name and renamed
when complete (see [file-format.md](https://github.com/sparboom-git/opencheck/blob/main/docs/file-format.md)).
BCF 2.1 files are written with the same ZIP code. `bcf.rs` holds the BCF API
data types; `autorun.rs` the compact run history and the dashboard HTML.

## The application

The app is an [egui](https://github.com/emilk/egui) program run by eframe,
with the 3D view drawn by OpenCheck's own renderer on
[wgpu](https://wgpu.rs) (DirectX 12 or Vulkan on Windows, WebGPU in the
browser). The same source compiles to a desktop program and to WebAssembly.

**State.** One struct, `OpenCheckApp`, owns the federation, the view state
(what is visible, selected, ghosted, hidden, the section plane), the
checking state (rulesets, the last report, decisions and ratings), the
issues, the BCF Live connection and the dialogs. The panels are functions
over that struct. While a panel is drawn it collects what the user asked
for in a small `Actions` value, which is applied after drawing, so the
state changes in one place per frame.

**Background work** (`jobs.rs`). Loading models, opening and saving
projects and running checks happen on threads that report back over a
channel, so the window never freezes. Every job carries the session
generation it was started in; a result from a project the user has since
closed is dropped.

**Rendering** (`render/`, `scene.rs`). Geometry is uploaded to the GPU once
per model in chunks of up to four million vertices. Each element has a slot
in a mode buffer (hidden, normal, ghosted, selected, hovered, finding side A
or B, or painted in a colour for the visual checks); changing how things
look rewrites that small buffer, not the geometry. Picking, snapping and
measuring run on the CPU against the same meshes.

**Desktop and browser** (`platform.rs`). The differences are kept in one
module: on the desktop work runs on threads and files go through the
system's dialogs; in the browser work runs on the page, picked or dropped
files arrive as bytes, and "saving" downloads a file. Modules that only make
sense on the desktop (BCF Live's HTTP client, autorun set-up, the Claude
connection) are compiled out of the browser build.

## The command line tool

`opencheck` has subcommands for inspecting a model (`info`, `tree`,
`props`), running checks (`check`, with rulesets, levels and IDS files),
listing and exporting the built-in standards (`rulesets`, `classifications`,
`export-ids`), and
two that run unattended:

- **`autorun <config>`** reads an `autorun.json` written by the app, takes a
  lock file in the output folder, reads the listed IFC files from their
  paths, compares size, date and SHA-256 with the last run, runs the chosen
  rulesets and visual checks, and writes one compressed JSON file per run,
  the dashboard and a log to the output folder. The app can register it in
  Windows Task Scheduler.
- **`mcp`** is a Model Context Protocol server on standard input and
  output. Claude Desktop starts it; it holds no models and sends each tool
  call to the running app over a local connection (see below).

## What is stored where

| What | Where | Contents |
|---|---|---|
| Project | the `.opencheck` file you save | IFC files as imported, rulesets, IDS files, decisions, suggested categories, the triage file, issues with viewpoints, the working area, visual checks, the autorun configuration and the view state. No sign-ins |
| Ruleset library | `%APPDATA%\OpenCheck\rulesets\` | Your own rulesets as TOML, shared by all projects |
| App settings | `%APPDATA%\OpenCheck\settings.json` | Your initials, the theme and whether dialogs open in windows of their own |
| Window state | eframe's own folder under `%APPDATA%` | Window size and position, and whether the welcome note is turned off |
| BCF Live sign-ins | `%APPDATA%\OpenCheck\bcf-servers.json` | Server addresses, client id and secret, access and refresh tokens, in clear text |
| BCF Live log | `%APPDATA%\OpenCheck\bcf-log.txt` | Every request to the BCF server and its answer (up to 4 000 characters each), without tokens; starts over at 1 MB |
| Claude connection | `%APPDATA%\OpenCheck\claude-link.json` | Port and key of the local connection, only while it is switched on |
| Pictures for Claude | `<project> pictures`, a folder next to the project file | The PNG pictures of findings and of the 3D view Claude asked for; made only on request, never cleaned up by OpenCheck |
| Autorun | the output folder you choose | `autorun.json`, `autorun.bat`, `state.json`, the lock file, the run history, the dashboard and the log |
| Browser version | the browser's storage for the page | Only whether the welcome note is turned off. Nothing else is kept between visits |

On Linux and macOS the `%APPDATA%\OpenCheck` folder is the XDG configuration
folder. Deleting the folder removes every sign-in and setting; projects are
not affected.

## Security and privacy

The short version: OpenCheck has no account, no licence server, no
telemetry, no crash reporting and no update check. Models are read from your
disk and stay there. The program makes no network connection at all unless
you switch one of two features on, and each of them is described below with
exactly what it sends. Everything here can be checked in the source: the
only HTTP client is in `bcf_live.rs`, the only listening sockets are in
`bcf_live.rs` (the sign-in callback) and `claude_link.rs`, and the only
outgoing local connection is in the CLI's `mcp.rs`.

### Your models

- The desktop program reads IFC files from the paths you give it and keeps
  them in memory. Saving a project writes a copy of each file, byte for
  byte, into the `.opencheck` ZIP. Nothing is sent anywhere.
- The browser version is a static page on GitHub Pages: the WebAssembly
  program, the fonts and the icons, and nothing else. There is no server
  behind it. Files you pick or drop are read by the browser into the page's
  memory with the File API and are never uploaded; the page makes no
  requests after it has loaded. Projects, reports and BCF files are produced
  in the page and downloaded. Closing the tab forgets everything except the
  welcome-note setting.
- Reports and dashboards are single self-contained HTML files with the
  pictures embedded. They load no scripts, fonts or images from the
  internet, so they can be opened offline and handed on as files.

### Connections you can switch on

**BCF Live (Dalux).** Off until you add a server and sign in. Then:

- Sign-in uses the server's own OAuth2 flow in your browser; OpenCheck never
  sees your password. It listens on `localhost` on a port of your choice for
  the browser to come back with the code, checks a random `state` value,
  and exchanges the code for tokens over HTTPS.
- What is sent to the server, and only when you press *Send*: the issues
  you chose, as topics with title, description, status, priority, type,
  phase, assignee and discipline labels; the viewpoint with the camera, the
  GlobalIds of the objects and the section plane; and for new topics a PNG
  picture of the 3D view. *Sync* fetches the project's topics, comments
  and the lists of statuses, people and types. The model itself is never
  sent.
- Connections go to the address you entered, over HTTPS with the
  certificates of the Rust TLS stack (rustls). The sign-in and tokens are
  stored per user in `bcf-servers.json`, in clear text, never in the
  project file. Anyone who can read that file can act as you on the BCF
  server until the refresh token expires; keep the folder to yourself, and
  delete the file to sign out everywhere.
- The log in `bcf-log.txt` holds the requests and answers for
  troubleshooting. Tokens are left out; the project's user list that the
  server answers with is not.

**Claude connection.** Off by default. Switching it on does three things
and nothing else:

- The app opens a TCP socket on `127.0.0.1` (never on a network interface)
  with a random 128-bit key, and writes port and key to `claude-link.json`.
  A process on the same computer that knows the key can call the tools
  listed on [Claude connection](Claude-connection): read the project's
  models, findings, groups, elements and issues, take pictures of the 3D
  view, *rate* findings, and make issues if *Let Claude make issues* is on.
  It cannot approve anything, decide on findings, change or delete issues,
  change models or rulesets, or read files.
- Claude Desktop starts `opencheck mcp`, which relays Claude's tool calls to
  that socket. What Claude reads is sent by Claude Desktop to Anthropic:
  element names, IFC classes, types, systems, storeys, sizes, clash
  depths, coordinates, the rule names, the pictures of the 3D view Claude
  asks for, and property sets only if *Share element properties* is on.
  The geometry, the IFC files and the project file never leave the
  computer.
- Approval stays with you: suggestions show up in the Check tab and become
  decisions or issues only when you approve them. Issues Claude makes are
  marked *Issued by: Claude* and can be filtered out and removed. Check that your company's
  rules and the project allow the element data to be sent before using it.

### Things that run without the app

- **Autorun** runs `opencheck.exe autorun` locally, on a schedule. It reads
  the IFC files from the paths in `autorun.json` (typically a network
  share), and writes only to the output folder. It makes no network
  connection. The scheduled task starts `opencheck.exe` directly with the
  configuration file as its argument; `autorun.bat` in the output folder is
  only for running it by hand. Still, keep the output folder writable only
  by people who may change what the task checks.

### Inputs from others

OpenCheck reads files that often come from outside: IFC models, rulesets,
IDS files, projects and BCF files. They are treated as data, not as code:

- Rulesets are TOML with strict parsing. Script rules run in the Rhai
  interpreter with no access to files, the network, the clock or modules,
  with a limit on operations, call depth and string and array sizes, so a
  script you paste from a language model can waste time but cannot do
  anything to your computer.
- IDS and BCF XML are parsed by OpenCheck's own small parser, which does not
  resolve external entities or fetch schemas.
- Project and BCF files are ZIP archives read entry by entry; entries are
  never extracted to arbitrary paths on disk.
- Text from models and users is escaped in the HTML report and the
  dashboard.

### What is not there yet

- The Windows download is not code-signed, which is why SmartScreen warns.
  The source and the build workflow (`.github/workflows/release.yml`) are
  public; you can build the same binary yourself with `cargo build
  --release`.
- BCF Live tokens are stored in clear text in your user profile rather than
  in the Windows credential store.

If you find something that contradicts this page, that is a bug: please
[report it](https://github.com/sparboom-git/opencheck/issues).
