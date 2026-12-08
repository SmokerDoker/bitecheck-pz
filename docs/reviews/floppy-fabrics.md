# floppy-fabrics (preliminary review)

- Source: https://github.com/Svi-ra/floppy-fabrics-mod, tag `workshop/v0.8.0` (lightweight) = commit
  `c4621b9f201d32a4bebc66a8d86845def8dca1d3` (2026-11-21, "Release 0.8.0 on the Workshop")
- License: MIT (Copyright (c) 2026 Svi-ra). Author: Svi-ra. Requires ZombieBuddy (`ZBVersionMin=2.3.4`),
  `versionMin=42.21`.
- Release type: workshop (jar from Workshop item 3842366760, to be rebuilt from source by CI)
- Reviewed: 2026-12-08. Read completely: every file with a sensitive API (`LayerGuard`, `WindSwayCompat`,
  `RenderStateProbe`, `DoorSheets`, `FlagRegistry`, `Canvases`, `CurtainLight`, `FabricSound` (sound calls)),
  every entry point (`Main`, the 14 `Patch_*` files, `Hooks`, `LuaApi`, `FloppyFabrics`), `LayerRoute`,
  `HookWatch`, all Gradle files, `mod.info`, the Lua options file. Skimmed (class docs, imports, greps for
  mutations of game objects): the other pz-adapter classes (simulation glue, rendering math, JSON parsing) and
  all of `cloth-core` (pure Java physics). Shipped source: 64 files, 9,663 lines (`cloth-core` 14 files /
  2,641 lines, `pz-adapter` 50 files / 7,022 lines). Not shipped: `cloth-demo` (468 lines), tests and the
  `verify` source set (3,062 lines), `tools/*.py`. Commits after the tag (pending, not on the Workshop) were
  not reviewed.

## Jars

No jar is committed (only `gradle/wrapper/gradle-wrapper.jar`) and the Workshop jar was not available for
this review. For a scan, the shipped source was compiled locally with plain `javac` 25.0.5
(`--release 25 -proc:none -Xlint:all -Werror`, as the build) against `projectzomboid.jar` 42.22.2 and
ZombieBuddy 2.3.4 (SHA-256 `eb79b987…`, the jar CI uses). That jar is not the release; CI's two builds and
`bcz jar-compare` against the Workshop jar decide.

| Path | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `mods/FloppyFabrics/42/media/java/client/FloppyFabrics.jar` | (from CI) | 102 in the local build (84 `pzmod.floppyfabrics`, 18 `pzmod.floppyfabrics.cloth`) | local build: 1 hard, 36 soft | local build: every class declared in the source |

The local build compiled without a warning against 42.22.2 (the build uses `-Werror`).

## Build

- `settings.gradle`: three projects, `cloth-core` (physics, no PZ types), `cloth-demo` (dev harness),
  `pz-adapter` (patches, rendering, packaging). No `buildSrc`, no included builds, no `pluginManagement`, no
  `gradle.properties` (git-ignored; `gradle.properties.example` only documents machine paths).
- Root `build.gradle`: `java` plugin for all subprojects, `mavenCentral()`, `options.release = 25`,
  `-Xlint:all -Werror`, JUnit platform for tests. Version `0.3.0-SNAPSHOT` (only in the jar manifest's
  `Implementation-Version`; the manifest is ignored by the jar comparison).
- `cloth-core/build.gradle`: JUnit 6.0.0 BOM for tests only. Task `checkNoPzImports` (part of `check`) reads the
  source files and fails on `zombie.*` / ZombieBuddy imports; not run by `jar`.
- `cloth-demo/build.gradle`: `application` plugin, main class `ClothDemo` (writes PNG/CSV frames to `demo-out/`).
  No project depends on it, so it is **not in the shipped jar** and not built by `:pz-adapter:jar`.
- `pz-adapter/build.gradle`:
  - Plugin `io.github.zed-0xff.zb-gradle-plugin` **1.0.3** from the Gradle Plugin Portal (runtime dependency
    `org.bouncycastle:bcprov-jdk18on:1.78.1`). I downloaded the plugin jar (SHA-256 `b64fbc29e99349220040d2ec7086f36d7bce94231c940d1bc38c04a6c5f0056f`,
    14 Groovy classes) and read its constant pools with `javap`: it creates the extension `zbSigning`; in
    `afterEvaluate` it adds every `compileOnly` file whose name contains `ZombieBuddy` to the
    `annotationProcessor` configuration; it registers `signJarZBS` (Ed25519 signature of the jar's SHA-256 into
    `<jar>.zbs`, BouncyCastle) only when a Steam ID and key file are configured, otherwise it logs
    "No steamId/ed25519KeyFile configured, ZBS signing disabled". CI sets neither. ZombieBuddy 2.3.4 declares
    no annotation processor (its only `META-INF/services` entry is `java.security.Provider`), so the processor
    path adds nothing. Not a full bytecode review of the plugin.
  - `dependencies`: `implementation project(':cloth-core')`; game jar (`${pzInstallDir}/projectzomboid.jar`) and
    ZombieBuddy (`zombieBuddyJar`) `compileOnly`; JUnit and the game jar for tests.
  - `compileJava`: fails early if either jar is missing; adds `-Xlint:-classfile`.
  - `jar`: `FloppyFabrics.jar`, bundles `configurations.runtimeClasspath` (= the `cloth-core` jar only) via
    `zipTree`, `DuplicatesStrategy.EXCLUDE`. No resources in either project.
  - Tasks with side effects outside `build/`, none run by the proposed command: `deployMod` (Sync into
    `<modsDir>/FloppyFabrics`, default `~/Zomboid/mods`) finalized by `deployWorkshop` (Sync into
    `~/Zomboid/Workshop/FloppyFabrics/Contents/mods/FloppyFabrics` if that folder exists); `verifyPatches`
    (dev-only `JavaExec`: starts a JVM with the game jar, the mod jar and ZombieBuddy as `-javaagent` with
    `policy=allow-all` to check that the patches apply). `assembleMod` only syncs into `build/mod/`.
  - Signing is switched off in this commit (`zbsSigningPaused = true`, D106): the Workshop 0.8.0 jar ships
    without `.zbs` (a separate file anyway, not inside the jar).
- **Wrapper:** `gradle-wrapper.properties` → Gradle 9.5.0 (`-bin`), no `distributionSha256Sum`.
  `gradle-wrapper.jar` SHA-256 `497c8c2a7e5031f6aa847f88104aa80a93532ec32ee17bdb8d1d2f67a194a9c7` equals the
  official `gradle-9.5.0-wrapper.jar.sha256` from services.gradle.org: the genuine wrapper. `gradlew` /
  `gradlew.bat` are identical to the scripts in gradle/gradle at `v9.5.0` except that those add
  `-Dfile.encoding=UTF-8` to `DEFAULT_JVM_OPTS` (Gradle's own build). `gradlew` is stored without the
  executable bit. The release command does not use the wrapper: like the zombiebuddy release it downloads
  `gradle-9.5.0-bin.zip` and checks its SHA-256 (`553c78f5…`, also from services.gradle.org).
- **Network during the build:** Gradle distribution (pinned), the plugin and BouncyCastle from the Plugin Portal
  (not pinned: no `verification-metadata.xml`). The `jar` task does not need JUnit.
- **Game version:** the author built against 42.21.0 (README, RECON.md); one patch comment refers to 42.22.2.
  CI compiles against the current public branch. Not checked: which version that is. If it is older than 42.21,
  compilation fails and the release needs `game_branch`.

## What the code does

Client-side visual mod: flags, curtains, sheets, banners, bunting, awnings, tents and nets are drawn as
simulated cloth (Verlet/PBD particle grids in `cloth-core`) instead of a single sprite quad. Which tiles are
cloth comes from JSON data (`media/floppyfabrics/*.json`) plus curtains derived from sprite properties.

| Class / group | Purpose |
|---|---|
| `Main` | ZombieBuddy entry point: logs versions (`ZombieBuddy.getVersion()`, game version, `java.version`) and the list of Lua functions. Touches no game state. |
| `Patch_*` (15 ZombieBuddy advice classes) | Thin `@Patch.OnEnter/OnExit` wrappers that call `Hooks`; listed below |
| `Hooks` | All hook logic; every body is wrapped in `try/catch` → `FloppyFabrics.fail` (log once, disable for the session, hand objects back to vanilla) |
| `FloppyFabrics` | Global settings (volatile fields set from Lua), logging to `System.out`, the failure kill switch, the set of re-classified objects (weak) |
| `LuaApi` | 26 global `@LuaMethod`s (settings, status, debug) |
| `FlagRegistry`, `FlagJson`, `MiniJson`, `FlagDef`, `Runs`, `Curtains`, `DoorSheets` | Cloth definitions: JSON from active mods' folders, curtain definitions from sprites, multi-tile runs, door sheets |
| `Instances`, `FlagInstance`, `Prototypes`, `Scheduler`, `Detail`, `WindProvider`, `Interactions`, `BodyScan`, `Scenery`, `Decorations`, `LineInstance`, `CanopyInstance`, `MotionProbe` | Per-object simulation state, LOD/caps, wind from `ClimateManager`, colliders from characters/zombies/vehicles/tile geometry (read only) |
| `SpriteMesh`, `Projection`, `WallDepth`, `RenderStateProbe`, `Canvases`, `Overlay` | Drawing the bent sprite as sub-quads through the game's `TextureDraw`, depth handling, textures, debug overlay |
| `LayerRoute`, `LayerGuard`, `HookWatch`, `WindSwayCompat` | Keeping cloth in the per-frame render layer when another mod also patches `FBORenderCell` (D107–D109) |
| `CurtainLight` | Dim client-side light source behind a curtain the wind lifts |
| `FabricSound` | Looping cloth sounds on game sound emitters |
| `cloth.*` (cloth-core) | Pure physics: `Cloth`, `Canopy`, `StringLine`, `WindForce`, `GustNoise`/`GustField`, `Colliders`, profiles; only `java.util` |

**Patches** (all on rendering/window state, none on saving, networking or Lua):
`FBORenderCell.calculateObjectRenderLayer` (exit: cloth objects → `Translucent` layer), `IsoSprite.performRenderFrame`
(enter/exit: remember which cloth is drawn), `Texture.render` (two overloads, enter with `skipOn`: draw the cloth
mesh instead of the quad), `IsoSprite.startTileDepthShader` (enter: depth bias for wall cloths),
`IsoObject.getSpriteModel` (exit: draw a moving window sheet as 2D sprite, returns `null` model),
`IsoDoor.render` / `renderWallTile` (remember the door), `IsoDoor.renderCurtainModel` (skip the 3D sheet model
while it moves), `IsoWindow.ToggleWindow` / `smashWindow` / `syncIsoObjectReceive` (exit: re-classify that
window's curtains; the packet buffer and `UdpConnection` arguments are bound but not used), `UIManager.render`
(exit: per-frame bookkeeping, sound, overlay), and WindSway's `pzmod.windsway.GrassCapture.tryCaptureGrass` /
`tryCaptureWall` (another mod's classes: skip WindSway's capture for cloth objects; inert without WindSway).

**Game state written** (all in memory, nothing saved, nothing sent): bit 2 of `IsoSprite.depthFlags` on the
cloth sprites (`LayerRoute`; cleared again on disable), render-chunk invalidation (`invalidateRenderChunkLevel`),
`IsoLightSource` lamppost lights added/removed via `IsoCell.addLamppost/removeLamppost` (`CurtainLight`), sound
emitters taken from `IsoWorld.getFreeEmitter()` and returned. Return values of the patched methods as above.

## Sensitive APIs

**Instrumentation (`LayerGuard`) — the one hard finding (`unsafe`, "uses the instrumentation API").**
`findInstrumentation()` resolves four constant ZombieBuddy class names (`me.zed_0xff.zombie_buddy.Agent`,
`Loader`, `PatchEngine`, `PatchTransformer`) with `Class.forName(name, false, loader)` through the mod's own
class loader and the system class loader, then looks for a static field whose type is
`java.lang.instrument.Instrumentation`, makes it accessible and reads it. In ZombieBuddy 2.3.4 that is
`Loader.g_instrumentation` (package-private; checked with `javap`). `retransform(FBORenderCell.class)` then
calls `isRetransformClassesSupported`, `isModifiableClass` and `retransformClasses(FBORenderCell.class)`.
The target is a class literal; no other class is ever passed. It runs only from `LayerGuard.tick()` when
the FBO renderer is on and `HookWatch` reports that the `calculateObjectRenderLayer` hook has not run during
180 frames with the world drawn, and `HookWatch` is a single static instance, so at most once per game
session. `retransformClasses` re-runs the transformers already registered with the JVM (ZombieBuddy's), so
ZombieBuddy re-applies the patches it already knows. The mod supplies no bytes.

**ClassLoader verdict: not runtime code loading.** The only `ClassLoader` use is `getClassLoader()` /
`getSystemClassLoader()` as arguments to `Class.forName(…, false, …)` with constant names of ZombieBuddy's own
classes. No `defineClass`, no own class loader, no URLs, nothing read from files or Lua. The scanner reports
this as `unsafe` (instrumentation), not `code-loading`; `Class.forName` is a soft `reflection` finding. The
power it grabs is still large: with the JVM's `Instrumentation` object a mod could redefine any loaded class.
This code uses it for exactly one call on one constant class, but a trusted reviewer has to accept the
`unsafe` finding with `bcz except`.

**Reflection** (all with constant names, read only):
- `DoorSheets.inside`: `IsoDoor.class.getDeclaredField("curtainInside")`, `setAccessible(true)`, `getBoolean`.
  On failure door sheets stay vanilla.
- `RenderStateProbe` (static initializer): `MethodHandles.privateLookupIn(GenericSpriteRenderState)` and
  `findVarHandle` for `texture1Cutaway`, `texture2Cutaway`, `wallShaderTexRender`; only `get`. If any is
  missing the mod draws nothing of its own.
- `WindSwayCompat`: `Class.forName("pzmod.windsway.BatchSequencer", false, own loader)`, `privateLookupIn`,
  `findStatic("onVanillaTranslucentDraw", (IsoObject, boolean)void)` and `invokeExact` with the object being
  drawn. Calls another mod's (WindSway's) method; stops calling it after the first exception.
- `LayerGuard`: see above.

**Files** (`FlagRegistry.ensureLoaded`, soft `files`): for every active mod
(`ZomboidFileSystem.instance.getModIDs()` → `ChooseGameInfo.getModDetails`) lists `*.json` directly in
`<commonDir>/media/floppyfabrics` and `<versionDir>/media/floppyfabrics` (`File.listFiles`), reads them with
`Files.readString` (UTF-8) and parses them with the mod's own strict `MiniJson`. Fallback: the path the game
resolves for `media/floppyfabrics/flags.json`. Read only, paths built from the game's mod list plus a constant;
no writes anywhere. Any other active mod can add or override cloth definitions by data (documented, D52).
Texture names from that data go to the game's `Texture.getSharedTexture` (`Canvases`).

**Method handles** (soft, 34 classes): checked per class with `javap` on the local build: string
concatenation (`StringConcatFactory`) in 23 classes, record methods (`ObjectMethods`) in the records
`Decorations$LineKey`, `DoorSheets$Placement`, `FlagDef$Point/Rect/StaticQuad`, `FlagJson$Parsed`,
`Instances$GroupKey`, `Runs$Place`, lambdas (`LambdaMetafactory`) in `Decorations`, `FlagRegistry`,
`Instances`, `Prototypes`, `Runs`. The real reflective uses are the three classes above.

**Native / sound:** `FabricSound` calls the game's own FMOD binding `fmod.javafmod.FMOD_Channel_SetLowPassGain`
on a channel it started itself, plus `BaseSoundEmitter` play/volume/pitch/stop. The mod loads no native code.

**Not present:** network, sockets, URLs, processes, `System.load*`, `Unsafe`, `jdk.internal`, scripting,
deserialization, threads, environment variables, `System.exit`, writes to files, `LuaManager`, Steam APIs,
packets sent. No obfuscation (the hex constants are hash/noise seeds in `GustNoise`, `Instances`,
`FabricSound`).

## Lua-callable surface

`LuaApi` (scanner: soft `lua`; no `lua-access` finding because the class itself uses nothing sensitive):
26 globals `FloppyFabrics_*`. All take booleans or numbers, which are clamped (e.g. `setCap` 1..1024,
`stress` 1..64, `simDistance` 5..200, `windBand` 0..1) and only set fields in `FloppyFabrics`, `WindProvider`,
`FabricSound`, `Detail`. `status()`/`wind()` return and log a status line. `testFailure()` makes the next cloth
draw throw on purpose (the mod then disables itself for the session). No strings, paths or class names come
from Lua. Any Lua mod can call these globals; the worst it can do is change the mod's visual settings or turn
it off.

The shipped Lua file `42/media/lua/client/FloppyFabrics/FloppyFabricsOptions.lua` (139 lines) builds the
Options > Mods page with `PZAPI.ModOptions` and calls these globals on `OnGameStart` and on apply. No
`require`, file access, commands or `loadstring`.

## Other files

`mod/42/mod.info` (`id=FloppyFabrics`, `require=\ZombieBuddy`, `javaJarFile=media/java/client/FloppyFabrics.jar`,
`javaPkgName=pzmod.floppyfabrics`, `ZBVersionMin=2.3.4`), `icon.png`, `media/floppyfabrics/flags.json` and
`decorations.json` (data), `pole_flag.png`, `media/scripts/FloppyFabrics_sounds.txt` (sound definitions
generated by `tools/sound/fabricsfx.py`), 32 `.ogg` files, translations (`Translate/*/UI.json` in 28 languages, `Mod.json` in 27),
`mod/common/README.txt`. Not shipped: `tools/*.py` (data/sound generators), `docs/` (incl. ~300 preview PNGs),
`Mod page/`, `.claude/workshop.json` (author's upload settings: item 3842366760, build command `deployMod`),
`RECON.md`, `DECISIONS.md`, `CHANGELOG.md`.

## Correctness vs. security

Security: nothing suggests malice. Every sensitive call has a stated purpose and constant targets; the
instrumentation grab is the only thing beyond what a render mod normally needs.

Correctness risks:
- 15 patches on render methods of a specific build (42.21.0, partly 42.22.2): a game update can make a patch
  stop matching (cloth stays vanilla) or, for `skipOn` patches on `Texture.render`, draw wrongly. The
  kill switch limits the damage to this mod's visuals.
- `retransformClasses(FBORenderCell)` re-applies every mod's ZombieBuddy patches on that class, by the author's
  own notes "a later re-apply stacks every mod's patches": another mod's advice on `FBORenderCell` may run twice
  after it.
- Patching WindSway's classes changes another mod's behaviour (by design, for compatibility).
- `CurtainLight` adds real client-side light sources: light levels near such windows change slightly while a
  curtain moves.
- `FloppyFabrics.VERSION` still says `0.6.0` in this commit (fixed after the tag); the status line is wrong.

## Things a reviewer should look at

- **Workshop ID.** The task named 3785740658; in this repository that is "Fence Sheets" (a different mod the
  README links to). The mod's own item is **3842366760** (`.claude/workshop.json`, `WORKSHOP_UPDATE_NOTES.md`,
  description). The registry entry uses 3842366760; please confirm on the Workshop.
- **Hard finding `unsafe`** (instrumentation in `LayerGuard`): needs a signed exception from a trusted reviewer.
  Decide whether "re-apply our ZombieBuddy patch on one constant class, once per session" justifies it, or ask
  the author to drop `LayerGuard.retransform` (the layer route via `depthFlags` already covers flags, banners
  and decorations; only curtains, door sheets and attached banners depend on the hook).
- **The build runs third-party code in CI:** `zb-gradle-plugin` 1.0.3 and BouncyCastle 1.78.1 from the Gradle
  Plugin Portal, unpinned. I only read the plugin's constant pools. A pinned Gradle dependency verification
  file upstream would help.
- **Game branch:** CI's public branch must be ≥ 42.21 or compilation fails (`-Werror` also turns any new
  deprecation warning into a failure). Local compile against 42.22.2 passed.
- **Same class files as the Workshop jar:** only CI can check this. The author's ZombieBuddy jar at build time
  (from his Workshop folder) may have been newer than 2.3.4; a version with an annotation processor would have
  run during his build (the plugin adds it) and could have generated extra files.
- Whether `IsoCell.addLamppost` lights can affect gameplay (zombie sight / stealth) in single player.
- `Patch_TextureRenderEffects` targets an overload documented for 42.22.2; check it exists in 42.21 or
  `versionMin` is optimistic.

## Result

Nothing suspicious. Large, well-documented visual mod; file access is read-only JSON from mod folders, no
network, no processes, Lua surface limited to clamped numeric settings. One hard scanner finding (`unsafe`:
`java.lang.instrument.Instrumentation` taken from ZombieBuddy by reflection to re-apply its own patch on
`FBORenderCell`); the `ClassLoader` use is a lookup of ZombieBuddy classes by constant name, not code loading.
Release cannot become verified without a trusted reviewer's exception for `unsafe`.
