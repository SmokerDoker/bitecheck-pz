# stealth-overhaul (preliminary review)

- Source: https://github.com/CFind/pz-stealth-overhaul, commit `e74d7a607192668696b2e661be738f70a0f016a1` (2026-09-23, "Sandbox Options"; no tags, 3 commits in total)
- License: GPL-3.0 (`LICENSE`; `package.json` says `GPL-3.0-or-later`, the file headers say "version 3 … or (at your option) any later version"). Author: Connor (CFind). Requires ZombieBuddy (`require=\ZombieBuddy`), `versionMin=42.0`.
- Release type: published (the jar committed at this commit). The README calls the mod "in development"; `project.json` sets the Workshop visibility to `unlisted` and no Workshop item was found, so `workshop_id` is empty.
- Reviewed: 2026-12-08, all 10 Java source files of the mod completely (2366 lines), the 4 test files skimmed (827 lines, JUnit, not in the jar), `build.gradle`, `gradle.properties`, `settings.gradle`, the Gradle wrapper, `mod.info` (both copies), `project.json`, `package.json`, `.pzstudioignore`, `.emmyrc.json`, `.vscode/settings.json`. The 3 Lua files (2028 lines, all `client/`) only for calls into Java and for network/file functions.

## Jars

| Path | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `stealthoverhaul/42/media/java/StealthOverhaul.jar` | `11defa79696c815442a3b0a2f9d96f9fb09c15afb095563705348c7fbc35c29f` | 12 | 0 hard, 6 soft | all classes in source |

**The jar matches the source byte for byte.** Compiling `java/src/main/java` with `javac -g --release 25 -proc:none`
(Temurin 25.0.5) against the local `projectzomboid.jar` and ZombieBuddy 2.3.4 (SHA-256 `eb79b987…`, the jar CI pins)
gives 12 class files that are byte-identical to the 12 in the jar (class version 69; `-g` matches Gradle's default
debug info). The jar has only those 12 classes and a one-line manifest.

Other binary files in the repository, none of them part of the mod:

- `java/gradle/wrapper/gradle-wrapper.jar` (SHA-256 `7d3a4ac4de1c32b59bc6a4eb8ecb8e612ccd0cf1ae1e99f66902da64df296172`)
  is the genuine wrapper of Gradle 8.14.3, the version in `gradle-wrapper.properties`: identical to the official
  checksum at `https://services.gradle.org/distributions/gradle-8.14.3-wrapper.jar.sha256`. `gradlew` is the stock
  Gradle 8.x start script. `gradle-wrapper.properties` has no `distributionSha256Sum`.
- `java/bin/main/**` and `java/bin/test/**`: 16 `.class` files, the output of the IDE's Java build (VS Code), sizes
  differ slightly from the Gradle output. Not packaged, not loaded by the game. Not compared.
- `console.txt` is a **symbolic link** (git mode `120000`) to `/home/red5/Zomboid/console.txt` on the author's machine,
  i.e. a dangling link everywhere else. Harmless, but `bcz inspect`/CI should not follow links out of the checkout.

## Build

`java/build.gradle`: plugin `java` only, toolchain JDK 26, `options.release = 25`, `mavenCentral()` only for the
JUnit test dependencies (`junit-bom` 5.11.4). Game jar and `ZombieBuddy.jar` are `compileOnly` from `pzGameDir`
(default: the author's path `/home/red5/…`; `gradle.properties` also sets
`org.gradle.java.installations.paths=/usr/lib/jvm/java-26-openjdk`). The `jar` task writes
`StealthOverhaul.jar` straight into `stealthoverhaul/42/media/java/`. No plugins besides `java`, no code generation,
no downloads in the build. The npm side (`package.json`, devDependency `pzstudio` ^2.2.0) is the author's
Workshop/mod-folder tooling and does not touch the jar. Not relevant for a `published` release, recorded for a
later `rebuild`.

## What the code does

Replaces the random zombie "spot" roll with a deterministic awareness meter per zombie/player pair. One ZombieBuddy
patch, everything else is math.

| Class | Purpose |
|---|---|
| `Main` | `main()`: prints the default config, binds the two setters (below), sets `StealthOverhaulAPI.javaLoaded`. |
| `IsoZombieSpottedPatch` | `@Patch` on `IsoZombie.spotted(IsoMovingObject, boolean)`, `@OnEnter(skipOn = true)` + `@OnExit`. See below. |
| `ExposureEvaluator` | Reads game state through public game API: distance, floor difference, light level of the player's square, rain/fog (`ClimateManager`), zombie sight/lore sight (`SandboxOptions`), look vector, `LosUtil.lineClear`, vehicles between (re-implementation of the private `isVehicleBetween` with `BaseVehicle.getIntersectPoint`), player movement/sneaking/running/aiming, traits `INCONSPICUOUS`/`CONSPICUOUS`, `checkIsNearWall`. Read only. |
| `DetectionFactors` | Pure math: range, angle, light, movement, posture, weather, cover, clothing factors. |
| `DetectionConfig` (+`Builder`) | Immutable config with defaults and validity check. |
| `SandboxConfig` | Reads the 27 `StealthOverhaul.*` sandbox options (`SandboxOptions.getOptionByName`, `asConfigOption().getValue()`), clamps every value, swaps the config when it changed. `Core.getDebug()` only decides whether to log again. |
| `AwarenessSystem` (+`SpotAction`) | `IdentityHashMap<zombie, IdentityHashMap<player, AwarenessRecord>>`, gain/decay per tick, state machine UNAWARE/SUSPICIOUS/DETECTED, purges expired records every 64 evaluations. |
| `AwarenessRecord`, `AwarenessState` | Data. |
| `StealthOverhaulAPI` | `@Exposer.LuaClass`, read-only getters for the Lua indicators (see "Lua-callable surface"). |

**The patch.** `enter` decides `PASS_THROUGH` (vanilla runs), `SKIP` (vanilla `spotted` is skipped: the zombie does
not spot the player this call) or `PROMOTE` (the `bForced` argument is set to `true`, so vanilla accepts the target).
It passes through when the config is off/invalid, the call is already forced, the arguments are not zombie+player,
in the vanilla cleanup cases (no square, smoke, dead or ghost-mode player, useless/grapple-only zombie), for remote
zombies on a client, and while the client connection is not ready. Any exception sets `spottingAdviceFailed`, logs
once and passes through for good. `exit` restores the bookkeeping vanilla only does on a random success when the
mod promoted the call: `timeSinceSeenFlesh = 0`, `setTargetSeenTime(...)`, and the private fields `bonusSpotTime`
(720 or 120) and `canSeeTarget`.

## Sensitive APIs

- **Reflection (soft "method handles").** One real use: `IsoZombieSpottedPatch.bindBookkeepingHandles` calls
  `MethodHandles.privateLookupIn(IsoZombie.class, lookup())` and `findSetter` for the two private fields
  `bonusSpotTime` (`float`) and `canSeeTarget` (`boolean`), constant names, both present in the local game jar.
  They are only written with the values above. Everything else flagged as "method handles" is `invokedynamic`:
  string concatenation (`StringConcatFactory`) in `IsoZombieSpottedPatch`, `Main`, `SandboxConfig`,
  `StealthOverhaulAPI`, and a method reference (`LambdaMetafactory`, `DetectionFactors::new` for a `ThreadLocal`)
  in `ExposureEvaluator`. Checked in the bytecode.
- **Not present:** files, network, processes, native code, class loading, `Class.forName`, threads, `Unsafe`,
  `System.getProperty`/`getenv`, obfuscation. Output only via `System.out.println` and `printStackTrace`.
- **Game classes worth a look:** `zombie.network.GameClient`/`GameServer` only as flags
  (`client`, `server`, `connection.isReady()`); `Core` only for `getDebug()`; `SandboxOptions` read only.

## Network and multiplayer

No packets, no `sendClientCommand`/`sendServerCommand` (Java or Lua). The patch runs wherever `IsoZombie.spotted`
runs (the process that simulates the zombie: server, or the owning client) and skips remote zombies on a client.
Config comes from the world's sandbox options, so server and clients use the server's values. Nothing a client sends
is acted on.

## Lua-callable surface

`StealthOverhaulAPI` (exposed under its simple name): `isPatchActive`, `explainPatchStatus`, `getAwareness`,
`getAwarenessState`, `getEffectiveRange`, `getPotentialRange`, `angleFactor`, `getExposureRate`,
`getDetectionThreshold`, `getConfigRevision`, `getLastGainMultiplier`, `getLastDistance`, `getLastFacingDot`,
`getLastBlockedReason`, `wasLastExposed`, `currentWorldAgeHours`. Arguments are `Object`s checked with
`instanceof`, results are numbers, booleans or strings; no Java object is handed back to Lua. The getters apply
lazy decay to an existing record (`refreshForRead`) but never create one. Nothing here reaches files, network or
reflection. The Lua files (client only) call these getters and draw indicators/vision cones.

## Things a reviewer should look at

- Correctness, not security: the advice is inlined into `IsoZombie.spotted`, a hot path, and relies on the game's
  private field names `bonusSpotTime`/`canSeeTarget`; after a game update that renames them the setters stay null
  (logged once) and detected zombies would not lunge (`isTargetLocationKnown`), as the code comments say.
- Built against ZombieBuddy 2.x (`me.zed_0xff.zombie_buddy.Patch`, `Exposer`); class version 69 needs the
  game's Java 25 runtime. `versionMin=42.0` in `mod.info` is lower than what the jar really needs. No
  `[compat]` was set; the reviewer may want `project_zomboid`/`zombiebuddy` ranges after checking.
- Logging: the first skip per pair plus at most one skip line per second and one reject line per second go to
  `console.txt`.
- Records keep strong references to zombie and player objects until they expire (purge every 64 evaluations,
  default expiry from the sandbox). Small leak window, not a security issue.
- "In development" per the README; no Workshop item was found. If one appears, check that its jar has the hash
  above, or make a new release.

## Result

Nothing suspicious. A small, readable gameplay mod: one patch on zombie spotting, two private setters through a
constant-name method handle, read-only Lua getters, no file, network, process or native access. The committed jar
is byte-identical to a build of the source.
