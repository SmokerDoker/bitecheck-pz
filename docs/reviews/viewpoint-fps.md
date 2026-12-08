# viewpoint-fps (preliminary review)

- Source: https://github.com/mycansever/ViewpointFPS, commit `22d70bbcbd05ca17770c9d7f68d81d8536a3dd0c` (2026-10-26, "v3.1.0"; no tags)
- License: MIT (relicensed from Unlicense in `9fd9edd`). Author: mycansever ("ViewpointFPS Project" in `mod.info`).
  Requires ZombieBuddy (`ZBVersionMin=1.5.0`) and, to do anything useful, Project Viewpoint
  (Workshop 3809306528). Client only.
- Release type: published (the jar committed at `42/media/java/client/build/libs/vpfps.jar`)
- Reviewed: 2026-12-08. Every Java file (20 files, 2241 lines), the compile stubs in `tools/stubs`
  (4 files, 120 lines), all three Lua files (567 lines), `mod.info`, `build.gradle`, `build.sh`,
  `build.ps1` (read, not run), `.gitignore`, the README (English and Turkish sections; the Turkish
  part mirrors the English one). `tools/make_poster.ps1` was only grepped (no network or process
  calls; not shipped). The docs (`docs/*.md`, `aciklama.md`, `yenilikler.md`) were skimmed.

## Jars

| Path | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `42/media/java/client/build/libs/vpfps.jar` | `138b45de5469d897c76a55789eb11a9e6e0223babb77eecf88cd0004584014f1` | 27 | 0 hard, 22 soft | all classes in source |

The jar was last changed in `22d70bb` itself (it is not an older build). It contains only
`dev/vpfps/*` and a manifest (`Created-By: 24.0.1 (Oracle Corporation)`), no stub classes.

**Rebuild comparison.** The sources plus `tools/stubs` compile without the game jar and without
Viewpoint.jar: all game and Viewpoint classes are reached by reflection, and the ZombieBuddy and
Byte Buddy annotations come from the repository's own stubs. Compiled with
`javac --release 17 -proc:none` (Temurin 21): 24 of 27 classes are byte-identical to the jar; the
other three (`FrameCapControl`, `GpuStats`, `ViewpointMemory`) differ only in synthetic lambda
names (`lambda$setCap$0` vs `lambda$setCap$3` and so on: JDK 24 numbers lambdas per method, JDK 21
per class). With those names normalized, `javap -v -p` output is identical. So the jar matches the
source at this commit.

## What the code does

An adaptive "quality governor" for Viewpoint: it measures frame times, and when frames are too
slow it lowers a set of Viewpoint's own settings (inside the ranges Viewpoint declares), and raises
them again when frames are fast. It also shows an overlay, a settings panel, and lets the player set
Viewpoint's frame cap in game.

| Class | Purpose |
|---|---|
| `Main` | ZombieBuddy entry: logs, `Config.load()`, starts the daemon thread `VPFPS-ConfigWatch`, and calls `Exposer.exposeClass(Bridge, "VPFPSBridge")` by reflection as a fallback to the annotation |
| `Config` | settings in `~/Zomboid/vpfps.properties` (see Files); values clamped on load; watcher reloads every 5 s when the mtime changes; first run sets two defaults from `availableProcessors()` |
| `Log` | prints to stdout and appends to `~/Zomboid/Logs/vpfps.log` |
| `Patch_GameWindow` | `@Patch.OnEnter/OnExit` on `zombie.GameWindow.frameStep`: frame start/end timing, drives the governor |
| `Patch_FP`, `Patch_FPCapture` | enter/exit timing on `viewpoint.FP.renderWorld` and `viewpoint.FP.captureWorld` (patching a Viewpoint class by name; no compile dependency) |
| `Patch_IngameState` | `@Patch.OnExit` on `zombie.gameStates.IngameState.render`: draws the overlay |
| `FrameGovernor` | ring buffers of frame times, p90/mean every 500 ms, steps the CPU or GPU factor (0.30 to 1.00) down or up, calls `ViewpointKnobs.applyFactor`; writes a CSV row every 5 s when `statsExport` is on |
| `ViewpointKnobs` | binds 15 static `LiveSettings$Number` fields of Viewpoint classes (constant class/field names, e.g. `viewpoint.far.FarWorld.REACH`), reads their private `min`/`max`, calls `get()`/`set(float)` |
| `ViewpointMemory` | would scale 12 `viewpoint.platform.Pool` budgets (`chosen.set`, `limit(long)`); VRAM telemetry from `viewpoint.platform.VideoMemory.freeMiB/totalMiB/evictions` (see bug below) |
| `FrameCapControl` | `viewpoint.game.FrameCaps.setGameCap/setMenuCap/gameCap/menuCap`, field `UNCAPPED` |
| `GpuStats`, `PresentCounter` | read-only: `viewpoint.platform.GpuBusy.percent()`, `Profile.NAMES`/`recentGpuMs`, `FrameTimes.count` |
| `KeyPoller` | per frame `org.lwjglx.input.Keyboard.isKeyDown(overlayKey)`; skips while `zombie.core.input.Input.instance.isDoingTextEntry()`; toggles the overlay and saves the config |
| `Overlay` | finds `zombie.ui.TextManager.instance` and a `DrawString` overload by reflection, draws 3-6 lines |
| `PZOCompat` | detects PZ_Optimization (directory `~/Zomboid/pzopt` exists, or classes `pzopt.Main/Opts/PZOpt/Properties` loadable); if found, turns its own overlay off |
| `Bridge` | the Lua API (below) |
| `Guard`, `Stats` | circuit breaker (disables a feature after N failures, logs), frame-time statistics |

**Reflection.** Many uses, all with constant class and field/method names written in the source
(Viewpoint classes, `zombie.ui.TextManager`, `zombie.ui.UIFont`, `zombie.core.input.Input`,
`org.lwjglx.input.Keyboard`, `me.zed_0xff.zombie_buddy.Exposer`, the `pzopt.*` probes).
`setAccessible(true)` only on Viewpoint's fields/methods and `Input.instance`. Writes go only to
Viewpoint settings through their own `set` methods (`LiveSettings$Number.set`, `Pool.limit`,
`FrameCaps.set*Cap`); no reflective field writes. No name comes from Lua or from a file.

**Files** (all paths from `System.getProperty("user.home")`, fixed names, inside `~/Zomboid`):

- `~/Zomboid/vpfps.properties`: read with `Properties.load`, written by `Config.save()` via
  `vpfps.properties.tmp` + `Files.move(REPLACE_EXISTING)`. Only the 17 known keys are written,
  values are the clamped fields.
- `~/Zomboid/Logs/vpfps.log`: append only, never rotated or truncated.
- `~/Zomboid/vpfps-stats.csv`: append only, only with `statsExport=true` (default off).
- `~/Zomboid/pzopt`: existence check only.

Uses `user.home`, not the game's cache directory, so with `-cachedir=` the files still go to
`~/Zomboid`. No other file access.

**Not present:** network, processes, native code, class loading or `defineClass`, `Unsafe`,
deserialization, obfuscation. One extra thread (the config watcher, daemon).

## Lua and other files

`VPFPSBridge` (via `@Exposer.LuaClass` and the reflective fallback) is a global Lua table with ~50
static methods: getters (fps, frame times, GPU busy, VRAM, knob/memory dumps, status strings) and
setters that take only `boolean`, `double` or a mode `String` (`setGovernor` compares it with
`adaptive`/`off`, everything else means fixed). Every setter clamps its value and calls
`Config.save()`; `setGameCap`/`setMenuCap`/`uncapGame` call Viewpoint's `FrameCaps`. No path, URL or
class name is accepted from Lua. Any Lua code on the client (other mods, including server-sent Lua
in multiplayer) can call these; the worst it can do is change these performance settings and
Viewpoint's frame cap.

Lua files (`42/media/lua/client/VPFPS/`): `VPFPS_Bootstrap.lua` (nil-safe bridge wrapper, F8 key,
prints status on game start), `VPFPS_Options.lua` (PZAPI.ModOptions page; pushes changed values to
the bridge about 3 times a second), `VPFPS_Panel.lua` (the F8 ISPanel; requires only
`ISUI/ISPanel` and `ISUI/ISButton`). No file access, no `loadstring`, no
`sendClientCommand`/`sendServerCommand`, no URLs.

## Multiplayer

Client only: no packets, no client or server commands, no server-side code. Patches only time
frames and draw text.

## Correctness notes (not security)

- **Memory scaling never runs.** `ViewpointMemory.ensureBound()` is never called, so the pool list
  stays empty and `setMemoryScale` / `memoryScale` do nothing; the README and panel advertise
  RAM/VRAM pool control. Only the VRAM readout works. If the author fixes this: `applyScale` clamps
  the scale to 0.1-2.0 but not the result to the pool's `max`, and it would also run on the config
  watcher thread (`Config.maybeReload`), not the game thread.
- **Persistent changes to Viewpoint's settings.** `FrameCaps.set*Cap` "apply AND persist" (the
  mod's own comment), and `ViewpointMemory` calls the "persistent" `chosen.set`. If
  `LiveSettings$Number.set` also persists, governor-lowered knob values could be saved by
  Viewpoint and become the next session's "stock" (the stock value is captured at bind time and
  only ratchets upwards). Not verifiable without Viewpoint.jar.
- Governor knob writes happen on the game thread (frame hook); `Config.maybeReload` calls
  `FrameGovernor.applyAll` from the watcher thread, which also writes Viewpoint settings off the
  game thread.
- `vpfps.log` grows without limit.
- The README is partly out of date (v1/v2 knobs such as `meshBudgetMs`, `renderScale`,
  `Patch_ChunkBuilds` no longer exist in v3).
- Breaks only its own features when Viewpoint changes (Guard turns a failing feature off).

## Soft findings

- `files` (4): `Config`, `Log`, `StatsExporter`, `PZOCompat`, as listed under Files.
- `lua` (1): `Bridge`, the `@Exposer.LuaClass` above.
- `reflection` (17 classes): the constant-name reflection described above (`Field`, `Method`,
  `Class.forName` in `FrameCapControl`, `GpuStats`, `KeyPoller`, `Main`, `Overlay`, `PZOCompat`,
  `PresentCounter`, `ViewpointKnobs`(+`$Knob`), `ViewpointMemory`(+`$PoolKnob`)). Every
  "method handles" entry is an `invokedynamic` bootstrap only: `StringConcatFactory` (string
  concatenation) in `Bridge`, `Config`, `FrameGovernor`, `Guard`, `Log`, `ViewpointKnobs` and others,
  and `LambdaMetafactory` (the `Guard.run(() -> ...)` lambdas and `Config::watchLoop`) in
  `FrameCapControl`, `GpuStats`, `KeyPoller`, `Main`, `Overlay`, `PresentCounter`, `StatsExporter`,
  `ViewpointMemory`. Checked with `javap -v -p`.

## Things a reviewer should look at

- **Which jar do players have?** The README links no Workshop item, and the repository has no
  `workshop.txt`. A web search finds Workshop item 3820156996 "Viewpoint FPS Optimization" by
  "kanksmankscanks", updated 2026-11-10, describing version **4.1** and an F12 panel, while the
  repository stops at 3.1.0 (2026-10-26). If that is the same mod, Workshop players run a newer jar
  that is not in this repository, and this `published` release would verify only the GitHub jar.
  Steam showed a "removed ... violates Steam Community & Content Guidelines" notice for this item,
  but the same notice appeared for Viewpoint and ZombieBuddy themselves, so it may be an artifact
  of fetching without a login. Please check on Steam. `workshop_id` is left empty for now.
- The `published` release needs no game jar; a `rebuild` would also be possible (the build needs
  only the repository's stubs), but the author's script (`jar --create` without `--date`) is not
  reproducible.
- Layout: the mod has `42/` with `mod.info` but no `common/` folder (git does not keep empty
  folders). `bcz inspect`'s layout check accepts it; whether Build 42 loads it without `common/`
  is to be confirmed (the Workshop copy may have one).
- `mod.info` requires only `\ZombieBuddy`, not Viewpoint; without Viewpoint the mod only measures
  and shows the overlay.
- The memory-scaling bug and the possible persistence of lowered Viewpoint settings (above); worth
  reporting upstream.

## Result

Nothing suspicious. The code does what it claims (minus the dead memory scaling): reflection into
Viewpoint's settings with constant names, three files of its own in `~/Zomboid`, no network,
processes or native code, no multiplayer surface. The open point is whether this GitHub jar is
what players actually install (Workshop 4.1 vs repository 3.1.0).
