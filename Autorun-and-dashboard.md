# Autorun and dashboard

**English** · [Dansk](Autorun-og-dashboard)

[User guide](User-guide) › Autorun and dashboard

**Autorun** runs a project's checks on a schedule without opening OpenCheck.
It reads the project's IFC files from their (network) paths, keeps every run
in a history and writes a dashboard that shows how the project develops:
what is new and what was solved since the run before, per pair of
disciplines. Desktop only.

## Setting it up

1. Open the project and add the rulesets in the Check tab. Tick *Run with
   autorun* on the visual checks that should run too.
2. *File → Autorun…*.
3. Fill in the sections of the dialog (see the table).
4. *Save configuration*.
5. *Create scheduled task* to add it to Windows Task Scheduler on this
   machine, or *Run now* to try it once.

| Section | Meaning |
|---|---|
| *Project name* | Shown in the dashboard |
| *IFC files* | The files to check, one row each with its discipline and the path it is read from. *Browse…* points a row at another file, *Add IFC file…* adds more, *Use the project's models* starts the list over with the models loaded now. A path with no file behind it is shown in red |
| *Checks* | The project's rulesets to run. Their settings, the LOD level, the classification system and the IDS files are copied when you save; save again after changing them. The visual checks with *Run with autorun* run too |
| *Output folder* | History, `dashboard.html`, `autorun.log` and the lock file go here. On a network drive, everyone can open the dashboard |
| *When* | *Every day* or *Every week on* a weekday, at a time (HH:MM) |
| *Program* | The command line program `opencheck.exe` the task starts |

| Button | What it does |
|---|---|
| *Save configuration* | Writes `autorun.json` and `autorun.bat` into the output folder. The configuration is also kept in the project |
| *Run now* | Saves, then runs once in the background |
| *Create scheduled task* | Saves, then adds the task to Windows Task Scheduler on this machine. Change or remove it there |
| *Open dashboard* | Opens `dashboard.html` |

Use UNC paths (`\server\share\project\IFC\…`) rather than drive letters,
which may differ between machines. The task runs on the machine it is
created on, so that machine must be on and reach the network drive at the
time: your own computer, or a machine that is always on.

The task starts `opencheck.exe` directly, not `autorun.bat`, since anyone who
can write to the shared folder could change the bat file. Keep write access
to the output folder to the people who run the checks.

## What a run does

- A lock file keeps two machines from checking the project at the same time.
- A file still being copied is waited for; a run skips, saving nothing, when
  a file is missing or cannot be read, so its findings do not look solved.
- When no file and no check changed since the last run, the run stops.
  `opencheck autorun <folder>\autorun.json --force` runs anyway.
- Every run is kept as one compressed file in `history`, never changed
  afterwards.
- Every step goes to `autorun.log`.

## The dashboard

One HTML file with the data inside. It opens from a drive in any browser,
without installing anything or reaching the internet. It shows:

- a choice of check type: all, clashes, clearances, free zones, duplicates,
  information, scripts;
- findings now, new and solved since the last run;
- discipline against discipline for the latest run;
- findings, new and solved per run;
- the files of the latest run: discipline, size, objects, elements missing
  information, IFC schema, last change;
- objects and file size per file over time.

The dashboard is a preliminary view; its design is not finished. The history
is the record. See
[autorun.md](https://github.com/sparboom-git/opencheck/blob/main/docs/autorun.md)
for the details.
