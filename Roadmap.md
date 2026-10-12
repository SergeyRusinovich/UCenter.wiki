# 🗺️ UCenter Roadmap

**What comes after 1.0 — and what it means for you.**

_Last updated: October 2026 · The plan is informative, not a promise: steps have an order, not dates. The detailed engineering version lives in [`docs/roadmap.md`](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/roadmap.md) — if the two ever disagree, that file wins._

> ⚠️ **Using UCenter on Windows?** Since 1.0.0 your settings are finally saved, and the data folder moved from `%APPDATA%\UCenter` to `%APPDATA%\UCenter\UCenter`. The next release moves your saved measurements there automatically on first start. With 1.0.0 itself, move `measurements.json` to the new folder by hand.

## At a glance

| | Phase | What you get |
|:-:|---|---|
| ✅ | **1.0.0** | Native macOS and Windows app, live NMEA/UBX, sky plot, azimuth tool, receiver configuration, four languages |
| ✅ | **0 · Housekeeping** | Your Windows measurements come back automatically |
| ✅ | **1 · Baseline** | Real numbers on speed and memory — and they changed the plan |
| ✅ | **2 · Smoother UI** | Dashboard uses 3.5× less CPU, the console 2× less — cooler laptop, longer battery in the field |
| ✅ | **3 · Better console** | Instant filters, 10× more history, decoded fields for any message |
| 🚧 | **4 · Easier install** | Signed macOS app without warnings, Windows installer |
| ✅ | **5 · Data & licensing** | Future-proof measurement files, clear map imagery terms |

**Legend:** ✅ Shipped · 🚧 In progress · 📋 Planned · 🔍 Only if measurements show it is needed · ❌ Not planned

```mermaid
flowchart LR
    R["✅ 1.0.0"] --> P0["✅ 0 · Housekeeping"] --> P1["✅ 1 · Baseline"] --> P2["✅ 2 · Smoother UI"] --> P3["✅ 3 · Better console"]
    P0 --> P4["🚧 4 · Easier install"]
    P0 --> P5["✅ 5 · Data & licensing"]
    classDef done fill:#d3f9d8,stroke:#2b8a3e,color:#1b4332
    classDef active fill:#fff3bf,stroke:#e67700,color:#5c3c00
    class R,P0,P1,P2,P3,P5 done
    class P4 active
```

Phases 4 and 5 do not depend on the performance work and can happen at any time after phase 0.

## 📏 How we decide: measure first

UCenter is not slow today — but nobody has measured *where* it would become slow. So every performance step starts from a number and ends by measuring again. If the number does not move, the step is not done.

---

## 0 · Housekeeping ✅

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | Move old Windows measurements automatically | Measurements saved before 1.0.0 appear again, no manual steps |
| ✅ | Clean up merged branches | A tidier repository for contributors |
| ✅ | Update CI actions before GitHub retires Node 20 | Nothing visible — builds keep working |

<details>
<summary>Technical details</summary>

On startup, if `measurements.json` is missing in the new data directory but exists in `%APPDATA%\UCenter`, it is moved once and never overwritten; if the move fails, the app keeps using the old file. Background: [ADR 0016](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0016-windows-organization-name.md).
</details>

## 1 · Baseline ✅

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | A 10-minute reference recording at 10 Hz with all messages enabled | A shared, repeatable test drive for every change |
| ✅ | Benchmarks for the parser and the navigation and satellite models | Regressions in speed get caught |
| ✅ | A profile of the app replaying at 1×, 4× and maximum speed | We know where time actually goes |

### 🔎 What we found

| With this tab open | CPU at normal speed |
|---|---|
| Dashboard | ~35 % of one core |
| Console | ~15 % |
| Satellites | ~2 % |

_Measured on an Apple M1 Pro with a 10 Hz stream and every message enabled._

- **Processing data is not the problem.** UCenter chews through a 10-minute recording in under a second. Decoding, the position solution and satellite tracking together cost about 2 microseconds per epoch.
- **Drawing is.** The Dashboard map redraws ten times a second and rescales every map tile each time. The console relayouts its text on every update.
- **Hidden tabs cost nothing**, so there is no need to pause them.

So the plan changed: instead of moving calculations to a background thread (that idea, [ADR 0018](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0018-receiver-model-in-reader-thread.md), is rejected), phase 2 now goes after the map and the console. Full numbers: [baseline measurements](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/roadmap.md#baseline-measurements).

## 2 · Smoother UI ✅

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | Keep map tiles ready at screen resolution instead of rescaling them on every frame | No more work in background threads while the map is open; the thin seams between map tiles on Retina screens are gone |
| ✅ | Redraw the map only when the position marker actually moves on screen | The map redraws about 3 times a second instead of 11 while walking |
| ✅ | Update the console text at most four times a second | Console CPU halved, and the text is easier to read while it scrolls |

### 📉 Before and after

| With this tab open | Before | After |
|---|---|---|
| Dashboard | ~35 % of a core | **~10 %** |
| Console | ~17 % | **~9 %** |
| Satellites | ~2.5 % | ~2.5 % |

The biggest win was a surprise: every time a number on the Dashboard changed, the whole window was redrawn — 16 times a second. Numbers now update in place, and only the part of the window that changed is drawn.

## 3 · Better console ✅

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | A list-based console that lays out only visible lines | Filters and freeze react instantly; history grows from 5,000 to 50,000 messages |
| ✅ | Message details on selection | Click a line to see every decoded field |
| 🚧 | Repeat the measurements on Windows — the app runs and replays fine on GitHub's Windows machines, but they have no screen, so drawing can only be measured on a real Windows PC | The same numbers for Windows users |
| ✅ | Redraw the compass only when the heading visibly changes; Dashboard numbers update about three times a second | The Dashboard now uses **about 5 % of a core instead of 7.5 %** (6 % instead of 13 % at 4× replay) |

### 📊 What changed

- The console now keeps **50 000 messages instead of 5 000** — with no measurable extra memory.
- Switching between *All*, *NMEA only* and *UBX only* takes **a fraction of a millisecond**, even with a full history.
- At 4× replay speed the console uses **9 % of a core instead of 13 %**: it no longer gets more expensive as data arrives faster.
- Click any line to see **every field of the message**; hover a long line to read it in full.

## 4 · Easier install 🚧

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | Faster CI: parallel checks and compiler caching | Fixes and releases reach you sooner: a CI run now takes **about 4 minutes instead of 10** |
| 🚧 | Signed and notarized macOS app | Opens on first launch without a Gatekeeper warning. Signing with the Developer ID is ready; notarization waits for Apple credentials |
| ✅ | Windows installer (MSI) with a Start menu entry | Install, upgrade and uninstall like any other Windows app — for all users of the computer; the ZIP stays available |

## 5 · Data & licensing ✅

| Status | Item | What changes for you |
|:-:|---|---|
| ✅ | A version number in `measurements.json` | Future updates can upgrade your saved measurements safely |
| ✅ | Google imagery only after you accept its terms | Map sources whose terms allow public use |

---

## ❌ Not planned

| Idea | Why not |
|---|---|
| A QML / Qt Quick interface | A full rewrite of the interface and the map for benefits — animation, touch — that a desktop receiver tool does not need. See [ADR 0017](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0017-layers-and-presentation-models.md). |
| Moving calculations to a background thread | Measured: they take about 2 µs per epoch, far too little to matter. See [ADR 0018](https://github.com/SergeyRusinovich/UCenter/blob/main/docs/adr/0018-receiver-model-in-reader-thread.md). |
| Switching the language without reopening the window | The language changes rarely; reopening the window is far simpler than retranslating every widget. |

## ❓ FAQ

**When will a phase be ready?**
There are no dates. Phases are done in order, and each step lands on `main` only after CI passes on macOS, Windows and Linux.

**How do I get the new versions?**
From [Releases](https://github.com/SergeyRusinovich/UCenter/releases): a `.dmg` for macOS and a `.zip` for Windows.

**I have an idea or found a bug.**
Open an [issue](https://github.com/SergeyRusinovich/UCenter/issues). A recording of the receiver stream (**Record** in the connection panel) makes bugs much easier to reproduce.

**Why is the code shaped this way?**
Every architectural decision is written down in the [Architecture Decision Records](https://github.com/SergeyRusinovich/UCenter/tree/main/docs/adr).
