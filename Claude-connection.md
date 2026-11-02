# Claude connection

**English** · [Dansk](Claude-forbindelse)

[User guide](User-guide) › Claude connection

OpenCheck can work together with **Claude Desktop**. Claude reads the
findings of the open project, sorts them, suggests a criticality for each
and, if you allow it, makes issues for you. Everything stays in OpenCheck:
the suggestions and issues land in the project you have open, where you
approve, change or remove them. Nothing has to be copied between the two
programs, and Claude needs no access to your files.

The connection is only in the desktop program for Windows, and it is off
until you switch it on.

## How the connection works

Claude Desktop talks to other programs through the **Model Context Protocol
(MCP)**. A program offers a set of *tools* (functions with a name, a
description and parameters) and Claude decides which to call while it works
on what you asked. OpenCheck offers its tools through `opencheck.exe`, the
command line program that comes with OpenCheck.

```
Claude Desktop ──(MCP, standard input/output)──> opencheck.exe mcp
                                                    │
                     (TCP on 127.0.0.1, with a key) │
                                                    ▼
                                           OpenCheck (the open project)
```

1. Claude Desktop starts `opencheck.exe mcp` itself, as the entry
   OpenCheck added to its settings says. That small program holds no models
   and reads no files.
2. When Claude calls a tool, `opencheck mcp` passes the call on to the
   running OpenCheck over a local connection on `127.0.0.1` (this computer
   only, never the network). The port and a random key are in
   `%APPDATA%\OpenCheck\claude-link.json` while the connection is on;
   without the key, no other program can use it.
3. OpenCheck carries out the call on the project you have open, exactly as
   if you had clicked it, and sends back the answer: text (JSON), and
   pictures when Claude asked for them.
4. Claude reads the answer and goes on: calls another tool, or writes to
   you.

So Claude always sees the project as it is in OpenCheck right now: the
models you have loaded, the results of the last check, your decisions and
issues. What Claude changes shows up in OpenCheck at once.

If OpenCheck is closed or the connection is off, Claude gets the answer
*"OpenCheck is not open, or its Claude connection is off"* and tells you so.

## Set up (once)

1. Install [Claude Desktop](https://claude.ai/download) on the same
   computer as OpenCheck. Then **quit it completely**, also its icon in the
   notification area: it writes its settings file over while it runs.
2. In OpenCheck: *File → Claude connection…*
   - **Add OpenCheck to Claude Desktop** adds `opencheck` to Claude
     Desktop's settings (`claude_desktop_config.json`), keeping everything
     else in them. The file as it was is kept as
     `claude_desktop_config.json.bak`.
   - **Save the triage skill…** saves `opencheck-triage.zip`. Add it in
     Claude Desktop under *Settings → Capabilities → Skills*. The skill is
     the method Claude follows when it sorts findings: the C1–C3 categories,
     what is noise, and to work by groups.
3. Start Claude Desktop. Under *Settings → Developer* it lists `opencheck`.
   Start a new chat: tools are connected when a chat starts.

By hand, the entry in `claude_desktop_config.json` is:

```json
{ "mcpServers": { "opencheck": { "command": "C:\\path\\to\\opencheck.exe", "args": ["mcp"] } } }
```

After updating OpenCheck, restart Claude Desktop so it picks up new tools.

## Switching it on

Each time you want Claude to work on a project:

1. Open the project in OpenCheck and run the check.
2. *File → Claude connection…* and tick **Allow Claude to connect**.

The dialog has two more choices:

| Choice | What it does |
|---|---|
| *Let Claude make issues* | On: Claude may make issues when you ask for them. Off: Claude only suggests categories |
| *Share element properties* | On: Claude may read the elements' property sets. Off: only class, name, type, system, storey and size |

The dialog lists every call Claude has made, so you can follow what it
does. Untick *Allow Claude to connect* to close the connection.

## What Claude can do in OpenCheck

These are the tools OpenCheck offers. Claude picks them itself; you just ask
in plain words.

### Read the project

| Tool | What Claude gets |
|---|---|
| `project_info` | The models, the results per rule, how many findings are not yet rated, what C1–C3 mean, whether issues are allowed and how many there are |
| `triage_rules` | The project's own sorting rules and the examples where you corrected a suggestion |
| `list_groups` | Groups of alike findings: same rule and same kinds of elements on each side, with count, depth, systems, storeys and examples |
| `list_findings` | Findings one per row, filtered by group, rule, storey or status, with coordinates |
| `get_finding` | One finding in full: both elements, depth, storey, its coordinates and the elements around it |
| `get_element` | One element's properties (only with *Share element properties*) |
| `summary` | Where the review stands: rated, approved, left |

### See the model

| Tool | What Claude gets |
|---|---|
| `finding_pictures` | Pictures of up to 12 findings. OpenCheck turns the 3D view to each in turn, as for a BCF export, and puts your view back afterwards. By default only the finding's elements, in their models' colours, with the clash filling the picture. Claude can also ask for the rest faint (`ghost`) or shown, a normal or wide framing, and a view at an angle, from the top, a side or below |
| `view_picture` | A picture of the 3D view as you see it now, e.g. "what am I looking at?" |

Each picture is also saved as a PNG next to the project file
(*<project> pictures*). The OpenCheck window must not be minimized while
the pictures are taken. Coordinates are given both in the models' own IFC
coordinates (`ifc_point_m`) and from the origin OpenCheck shows the models
around (`point_m`).

### Suggest and make

| Tool | What it does |
|---|---|
| `rate` | Suggests a category (C1, C2, C3) for findings or whole groups, with how sure Claude is (0–1) and a short reason. Suggestions show up on the *Pre-sort* tab for you to approve |
| `list_issues` | The project's issues: title, status, category, responsible disciplines, who made them and when, and their findings |
| `create_issues` | Makes issues of findings or whole groups, one issue for all or one per finding, with category, title and description. Only with *Let Claude make issues* on |

### What Claude cannot do

Claude cannot approve its own suggestions, accept or reject findings,
change or delete issues, change models, rulesets or settings, run the check,
save the project, or read any file. Findings already in an issue, or that
you have decided on, are left alone when Claude makes issues.

## Working with Claude

### Sorting findings

Ask, for example: *"Gennemgå kollisionerne i OpenCheck og kategorisér dem"*
or *"Sort the clashes between ventilation and electrical"*.

With the skill, Claude works like this:

1. Reads `project_info` and the project's `triage_rules`.
2. Takes the groups (`list_groups`) rather than single findings. It looks
   at two or three findings of a group, and pictures of them if it is in
   doubt. When they are alike and the group lies in one system pair and one
   storey, it rates the whole group at once. Groups spanning several systems
   or storeys are taken storey by storey or finding by finding.
3. Looks at every C2 and C3 on its own.
4. Ends with a summary: what is C3, which groups it was unsure of, and what
   to look at first.

The suggestions come in while Claude works. On the *Pre-sort* tab each
finding gets a tag (`C2 80%`), the reason shows when you open it, and the
filter shows e.g. *Suggested noise*. Approve one finding, the ticked ones,
or in bulk (e.g. *Noise, 90 % sure or more*). *Approve as* another category
teaches Claude: the correction is kept as an example in the project and
read before the next review.

### The project's triage rules

A new project has no rules and no examples. *Triage rules* on the *Pre-sort*
tab opens them:

- **Rules**: the project's own rules in plain words, one per line, e.g.
  *"Insulation against pipes in shafts is always C1"* or *"Sprinkler pipes
  through beams are C3"*.
- **Corrected suggestions**: the examples kept when you approved a
  suggestion as another category, with Claude's reason. Remove those that
  should not be followed.

Claude reads both (`triage_rules`) before every review. They are saved in
the project, so each project has its own.

### Making issues

With *Let Claude make issues* on, ask for example: *"Lav issues af
ventilationskanalerne gennem væggene på 2. sal, ét issue pr. rum"* or
*"Make one C2 issue of group 4 with a description for the plumber"*.

Claude makes the issues directly in the Issues tab. Each issue:

- frames its findings in its viewpoint, like issues you make;
- gets the category, title and description Claude gave it;
- shows **Issued by: Claude** in its detail, and a ✦ in the list.

Issues you make yourself show your initials. They come from *File →
Settings… → You*; by default your Windows user name in capitals when it is
short (e.g. `DSP`). When you approve one of Claude's suggestions, the issue
is yours, since you made the decision.

Use **Filter** at the top right of the Issues tab to see only Claude's
issues, only yours, or those made on one day. Go through Claude's issues
there, change what needs changing, and remove what you disagree with.

### Asking about the model

Claude can also answer questions about the project without changing
anything: *"Hvor er de fleste kollisioner?"*, *"Vis mig de fem dybeste
kollisioner"*, *"Hvad ser jeg på?"* (a picture of your view). Claude can
also write a summary or a note in the chat; the data and the decisions stay
in OpenCheck.

## Data and privacy

What Claude reads is sent by Claude Desktop to Anthropic: element names,
IFC classes, types, systems, storeys, sizes, clash depths, coordinates, the
rule names, the pictures Claude asks for, and property sets only with *Share
element properties*. The IFC files, the models' geometry and the project
file never leave the computer. Check that your company's rules and the
project allow this before you use it. See
[Security and privacy](Architecture#security-and-privacy).

## When it does not work

| What you see | What to do |
|---|---|
| `opencheck` is not under *Settings → Developer* in Claude Desktop | Quit Claude Desktop completely (also in the notification area), click *Add OpenCheck to Claude Desktop* again, start Claude Desktop |
| Claude says OpenCheck is not open or the connection is off | Open the project, and tick *Allow Claude to connect* |
| Claude says there are no check results | Run the check in OpenCheck |
| Claude may not make issues | Tick *Let Claude make issues* |
| New tools are missing after an update | Restart Claude Desktop and start a new chat |
| Pictures fail | Do not minimize the OpenCheck window while Claude takes pictures |

More detail for developers: [claude-triage.md](https://github.com/sparboom-git/opencheck/blob/main/docs/claude-triage.md).
