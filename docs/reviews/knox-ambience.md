# knox-ambience (preliminary review)

- Source: https://github.com/milkingoats/knox-ambience, commit `3b6141c94428c19011886b04b2bb52953419a070`
  (2026-10-31 +13:00, HEAD of `main`; no tags, no GitHub releases).
- License: MIT. Author: milkingoats. Requires ZombieBuddy 2.x (`ZBVersionMin=2.3.4`, `ZBVersionMax=2.99.99`)
  and is meant to run with Project Viewpoint (Workshop 3809306528, proprietary, not bundled).
- Workshop: **none for Knox Ambience itself.** 3809306528 is Viewpoint's item. `docs/modlist.md` lists
  Knox Ambience as "ours" (local), `mod.info` has no Workshop ID and there is no `workshop.txt`.
- Proposed release type: none of `published`/`workshop` is possible — **no registry entry created**, see
  "Blockers". A `rebuild` entry looks feasible (draft below) if the coordinator wants one.
- Reviewed: 2026-12-08, every Java file of both mods (`mods/KnoxAmbience/java/src`, 14 files, 1065 lines;
  `mods/KnoxAmbienceTest/java/src`, 7 files, 301 lines), `build.gradle`, `settings.gradle`,
  `gradle.properties`, `gradle-wrapper.properties`, both `mod.info`, READMEs, `docs/PLAN.md`,
  `docs/modlist.md`. The shader pack (`shaderpacks/`, GLSL), the test mod's Lua and `tools/` (Python and
  PowerShell perf scripts, developer-only) were only skimmed.

## Jars

No jar is committed (`42/media/java/` holds only `.gitkeep`) and there is no download. Only
`gradle/wrapper/gradle-wrapper.jar` is committed; its SHA-256 `3b8a2577…68e98` equals the official
`gradle-9.8.2-wrapper.jar.sha256`, and `distributionSha256Sum` equals the official
`gradle-9.8.2-bin.zip.sha256`.

Local test build (javac 25.0.5, `--release 25`, `-proc:none`, against the 42.22 game jar and ZombieBuddy
2.3.4; classes only, no shader files) — not a jar anyone loads:

| Jar | Classes | Scan |
|---|---|---|
| KnoxAmbience (main mod) | 16 | **1 hard** (`unsafe`: Instrumentation in `CallSwap`), 12 soft |
| KnoxAmbienceTest (perf-test mode, separate mod) | 7 | 0 hard, 4 soft |

**Compiles without Viewpoint.** The compile classpath in `build.gradle` is only `pzJar` and `zbJar`
(`compileOnly`); ByteBuddy comes from the ZombieBuddy jar. Viewpoint and Rolling Hills are reached only by
reflection (`ShaderPackBase`) or by a ZombieBuddy `@Patch` that names the class as a string
(`wt.rollinghills.TrueWeatherCompat`). Both jars compiled cleanly against the current game (42.22).

## Build

Gradle 9.8.2 via the wrapper (pinned SHA-256). `java` plugin, toolchain and `--release` 25,
`repositories { mavenCentral() }` but no remote dependencies. `jar` packs the classes plus the shader
pack files (`shaderpacks/KnoxAmbience/**/*.{properties,frag,glsl,md}` under `shaderpack/KnoxAmbience/`)
and a generated `shaderpack/KnoxAmbience.index`. `install` copies the jar to `42/media/java/` and also
builds/copies the test-mode jar to `mods/KnoxAmbienceTest/42/media/java/`. No plugins beyond `java`, no
exec or download tasks.

## What the code does (KnoxAmbience)

Performance patches for smoother frame times, each with a switch in `Main`:

| Class | Purpose |
|---|---|
| `Main` | ZombieBuddy entry point: runs `ShaderPackInstall`, installs the two call swaps, prints a load report. |
| `CallSwap` | Gets ZombieBuddy's `Instrumentation` (private static `me.zed_0xff.zombie_buddy.Loader.g_instrumentation`, constant names, via `getDeclaredField` + `setAccessible`) and installs one ByteBuddy `AgentBuilder` with `RETRANSFORMATION` + `MemberSubstitution` on exactly the named target classes (`none().or(named(...))`). Checks the replacement class is the one the system class loader returns. |
| `Patch_WorldStreamer_threadLoop` / `_addJob` | (a) Swap: `Thread.sleep(ms)` inside `WorldStreamer.threadLoop` → a `wait` of at most `ms` that `addJob` (OnExit advice) ends early. |
| `Patch_Alarm_updateSound` | (c) Swap: `PrintStream.println(int)` inside `zombie.iso.Alarm.updateSound` → no-op while the switch is on. |
| `Patch_AmbientStreamManager_update`, `Patch_Alarm_update` | (c) 250 ms tick; `Alarm.update` skipped (`skipOn`) between ticks. |
| `Patch_ChunkSaveWorker_HotsaveAncilliarySystems`, `_Update` | (b) Single-player hot save at most every 30 s; a deferred save is run later through a `MethodHandle` (`privateLookupIn(ChunkSaveWorker)`, `findVirtual("HotsaveAncilliarySystems")`). Skipped when `GameClient.client` or `GameServer.server`. |
| `Patch_RollingHills_supports`, `ShaderPackBase` | (d) OnExit on Rolling Hills' `TrueWeatherCompat.supports(Object)`: if it said no, walk the Viewpoint pack's public `id`/`base` fields (reflection, max depth 16) and answer yes if the chain reaches `normal`/`default`/`vivid`. |
| `Patch_Core_EndFrameUI`, `FrameLog` | Per-frame hook for the debug frame log (below). |
| `ShaderPackInstall` | Copies the bundled shader pack into `viewpoint-shaderpacks/KnoxAmbience` (below). |

### Sensitive APIs, traced

- **Instrumentation (hard finding `unsafe`).** Used only by `CallSwap.install`, for the two call swaps
  above. Target classes are the constants `zombie.iso.WorldStreamer` and `zombie.iso.Alarm`, the call
  matchers and replacement methods are constants in this jar; `disableClassFormatChanges()`, so only
  method bodies change. The transformer stays installed for the JVM's lifetime and is only matched by
  those two names. Reading `Loader.g_instrumentation` depends on a private ZombieBuddy field (2.3.x).
  An exception (`bcz except`) by a trusted reviewer is needed.
- **FrameLog writes:** only when the game is started with `-Dknoxambience.framelog=true`. Then a daemon
  thread creates `<user.home>/Zomboid/Logs/knoxambience-frames-<yyyyMMdd-HHmmss>.csv` (or a folder from
  `-Dknoxambience.framelog.dir`) and writes one line per frame: frame number, ms since start, frame time,
  GC count and GC ms (from `GarbageCollectorMXBean`), and tags the patches set (`save.hotsave`,
  `save.hotsave.deferred`, `save.chunk`, `stream.request`, `stream.wake`). First line
  `# start_epoch_ms=…`. A shutdown hook flushes the queue. Nothing else is read or sent; no user data.
  Note: `user.home/Zomboid`, not the game's `-cachedir`.
- **ShaderPackInstall writes (always, unless `-Dknoxambience.shaderpack.install=false`):** target
  `ZomboidFileSystem.instance.getCacheDir()` (via reflection, constant names) → else the `-cachedir=`
  value parsed from `sun.java.command` → else `user.home/Zomboid`, then `viewpoint-shaderpacks/KnoxAmbience`;
  or `-Dknoxambience.shaderpack.dir`. Files come only from the jar's own resources listed in
  `shaderpack/KnoxAmbience.index`; every path goes through `resolveInside` (normalize + `startsWith`
  target), so `../` entries are refused. Writes via `.tmp` + move, writes `.knoxambience-install`
  (SHA-256 + path per file), and on update deletes only files listed in its own marker that the new pack
  dropped (also through `resolveInside`). A folder edited by the user or not installed by the mod is left
  alone. Stays inside `Zomboid/` by default.
- **Reflection:** `Loader.g_instrumentation` (above); `ZomboidFileSystem.instance.getCacheDir()`;
  Viewpoint `ShaderPack.id`/`.base`/`ShaderPacks$Active.pack` (read only, public fields);
  `ChunkSaveWorker.HotsaveAncilliarySystems` (private method, MethodHandle, constant name).
- **System properties read:** `knoxambience.*`, `user.home`, `sun.java.command` (only to find `-cachedir`).

No network, processes, native code, class loading, `Unsafe`, deserialization or obfuscation. No
Lua-callable code (`@LuaMethod`/`Exposer`).

### Soft findings (local build)

`files` on `FrameLog` and `ShaderPackInstall` (above). `reflection` on `CallSwap` (Field/Method, plus
lambdas), `ShaderPackBase` and `ShaderPackInstall` (Field/Method as above), `Patch_ChunkSaveWorker_Update`
(the `MethodHandle` above); on `Main`, `FrameLog`, `Patch_Alarm_updateSound`,
`Patch_WorldStreamer_threadLoop`, `CallSwap$1`, `CallSwap$Swap` only `invokedynamic` string
concatenation, lambdas and the record's `ObjectMethods` bootstrap.

## KnoxAmbienceTest (separate mod, perf-test mode)

Active only if `<cachedir>/Lua/knoxambience_autotest.txt` exists and has an `expires=` time in the future
(written and deleted by `tools/perftest/perf-test.ps1`). Then it holds the left mouse button "down" on the
loading screen (click-to-start), and `AutoDrive` overwrites the car's `clientControls` from the Lua global
table `KnoxAutoDrive` (route, speed) set by its own Lua file. Reads the config file only; Lua writes
status/route files in `Zomboid/Lua`. Soft findings: `files` (`AutoTest`, reading the config),
method handles = lambdas/string concatenation. A developer tool; it would need its own entry.

## Correctness (not security)

- The swaps change game code mid-method; the call matchers are by name and arguments, so a game update
  that adds another `Thread.sleep(long)` in `threadLoop` or `println(int)` in `updateSound` is swapped too.
- Hot save deferred up to 30 s: after a crash up to ~30 s of meta grid/animals/world map data can be lost
  (documented). Alarms update 4×/s (zombie attraction untested, per README).
- Relies on private ZombieBuddy 2.3.x internals (`Loader.g_instrumentation`); limited to ZB 2.x by `mod.info`.
- `FrameLog`'s writer thread loops forever while enabled (daemon, low priority).

## Blockers

- **Not on the Steam Workshop** and **no jar in the repository**, so neither `workshop` nor `published`
  applies. Players currently build it themselves.
- A `rebuild` release (CI builds, BiteCheck distributes the jar) looks possible: Gradle 9 jars are
  reproducible by default (no timestamps, fixed order), no remote dependencies, wrapper pinned. Not
  tested here (no Gradle run). Draft, **not created**:

```toml
mod = "knox-ambience"
version = "2026.10.31"
commit = "3b6141c94428c19011886b04b2bb52953419a070"

[build]
type = "rebuild"
jdk = "temurin-25"
command = "cd mods/KnoxAmbience/java && bash gradlew -q --no-daemon jar -PpzJar=$PZ_GAME_DIR/java/projectzomboid.jar -PzbJar=$ZOMBIEBUDDY_JAR"
artifacts = ["mods/KnoxAmbience/java/build/libs/KnoxAmbience.jar"]
```

  This needs a decision whether BiteCheck hosts jars of mods that have no distribution of their own,
  and the hard finding needs an exception either way.

## Things a reviewer should look at

- The `Instrumentation` use in `CallSwap`: confirm that only the two named classes are transformed and
  only the two constant calls are substituted (accept with `bcz except` if justified).
- `ShaderPackInstall` path handling (`resolveInside`, deletion only of marker-listed files) and that the
  target stays under `Zomboid/` (the `-cachedir` parsing from `sun.java.command`).
- Whether to register it at all without a Workshop item (author contact: is a Workshop upload planned?).
- The shader pack (GLSL) and the perf-test PowerShell (`Start-Process` elevated for PresentMon) were
  not reviewed in depth; the PowerShell is not shipped in any jar.

## Result

Nothing suspicious. FrameLog only writes frame timings to a CSV under `Zomboid/Logs` when explicitly
enabled; the shader pack installer writes only its own bundled files under
`Zomboid/viewpoint-shaderpacks/KnoxAmbience`. One hard finding (Instrumentation) with a narrow, readable
purpose. Not registrable as `published`/`workshop` (no Workshop item, no committed jar); no registry
entry was created.
