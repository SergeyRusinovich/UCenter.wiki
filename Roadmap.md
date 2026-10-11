# Roadmap: where UCenter goes after 1.0

UCenter 1.0.0 is out: a native C++20 / Qt 6 viewer and configurator for u-blox M9 receivers on macOS and Windows, with a GUI-independent core, receiver I/O in its own thread, tests without hardware, sanitizers and fuzzing in CI. This page explains what comes next and why, in plain terms. The detailed plan, with a "done when" criterion and a size for every step, is kept in the repository: **[docs/roadmap.md](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/roadmap.md)**. If this page and that file ever disagree, the file wins.

## The rule: measure first

The app is not slow today. Nobody has measured where it would become slow, though, and optimizing by guesswork tends to make code more complicated without making it faster. So the plan starts with numbers — a reference recording and benchmarks — and every optimization ends by repeating the same measurement. A step that does not move the number is not finished.

## Phase 0 — Housekeeping

Small things that should not wait:

- **Windows users keep their measurements.** Since 1.0.0, settings are finally saved on Windows ([ADR 0016](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0016-windows-organization-name.md)). As a side effect, the data folder moved from `%APPDATA%\UCenter` to `%APPDATA%\UCenter\UCenter`. The app will move an old `measurements.json` to the new place on first start. Until then you can move the file by hand.
- Old branches are deleted, and CI actions are updated before GitHub drops Node 20.

## Phase 1 — A baseline

A ten-minute recording at 10 Hz with every message type enabled becomes the reference workload. Benchmarks measure the frame reader and the navigation and satellite models on it. A profile of the app replaying it at 1×, 4× and maximum speed shows how busy the GUI thread is. These numbers are the yardstick for everything below.

## Phase 2 — Computation off the GUI thread

Frames are already decoded in the reader thread. The navigation solution and satellite tracking still run in the GUI thread, one message at a time, and the screens refresh on timers even when their tab is hidden. The plan, in three steps:

1. deliver frames in batches instead of one signal per frame;
2. refresh only the tab you are looking at;
3. move the navigation and satellite models into the reader thread and send the screens ready-made snapshots ([ADR 0018](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0018-receiver-model-in-reader-thread.md), proposed).

After this the GUI thread only paints. The output rate of the receiver and the replay speed no longer affect how responsive the window is.

## Phase 3 — Interface

- **A faster console.** The live NMEA/UBX stream moves to a list model that formats only the visible lines. Filters and freeze become instant, and the console can keep ten times more history.
- **Message details.** Selecting a line in the console will show the decoded fields of that message.
- **Smoother map panning**, by decoding map tiles in background threads. This is done only if the profile from phase 1 shows that tile decoding actually costs frames.

## Phase 4 — CI and delivery

- A CI run takes about ten minutes, almost all of it in the Linux checks run one after another. Splitting them into parallel jobs and caching compiler output should bring a run down to about four minutes.
- **macOS:** a signed and notarized DMG, so the app opens without a Gatekeeper warning.
- **Windows:** an installer with a Start menu entry, in addition to the ZIP.

## Phase 5 — Data and compliance

- `measurements.json` gets a format version, so that future changes can migrate old files safely.
- The Google satellite imagery source is either removed or made opt-in before wider distribution, since its terms do not allow direct tile access for public use.

## What is deliberately not planned

- **A QML interface.** The app keeps Qt Widgets. The layered structure and presentation models in the core give the testability that MVVM is usually chosen for, without rewriting the interface and the hand-drawn map ([ADR 0017](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0017-layers-and-presentation-models.md)).
- **Switching the language without reopening the window.** The language changes rarely, and reopening the window is much simpler than retranslating every widget.

## Following progress

Every architectural change gets a record in [docs/adr](https://github.com/SergeyRusinovich/UCenter/tree/main/docs/adr) before or with the code. Each step of the roadmap lands on `main` through a branch that passes CI on macOS, Windows and Linux. Releases are tagged `v*` and published under [Releases](https://github.com/SergeyRusinovich/UCenter/releases).
