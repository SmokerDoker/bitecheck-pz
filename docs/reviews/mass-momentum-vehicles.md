# mass-momentum-vehicles (preliminary review)

- Source: https://github.com/devatiywork/mass-and-momentum, tag `v1.0.5` = commit `f3868a456c9c0f7bba4f60e4d715481833b2c45c` (2026-10-13)
- License: MIT. Author: devatiywork (`mod.info`: "Jaime Lannister"). Mod id `LabVehiclePhysics`, `modversion=1.0.5`,
  `versionMin=42.21`, `require=\ZombieBuddy`, `ZBVersionMin=2.3.2`. Runs on clients and servers.
- One repository, one Workshop item (3810710740), **two mods**: this entry is "Mass & Momentum: Vehicle Physics";
  "Multiplayer Ragdolls" (`LabRagdollMP`) is [mass-momentum-ragdolls](mass-momentum-ragdolls.md). Both are built by
  the same `build.sh`.
- Release type: workshop (jar from Workshop item 3810710740, rebuilt from source by CI). No jar is committed.
- Reviewed: 2026-12-08. Completely: `build.sh`, `CHECKSUMS.md`, `README.md`, `mod.info`, and every Java file that
  uses a sensitive API or is an entry point: `Main`, `LabGate`, `Log`, `Dev`, `DevBuild`, `NativePatch`,
  `NativeBridge`, `CoopServerAgent`, `Patch_coopServerAgent`, `Patch_coopServerName`, `LabVehiclePhysicsNet`,
  `ViewpointCamera`, `Patch_nanPacketIn`, `Patch_vehiclePhysicsInit`, the network parts of `CorpseSync`,
  `TreeBreak`, `NanGuard` and `Patch_animalHitServer`, the file parts of `VehicleCfg` (1681 lines). The 3 server
  Lua files that receive client commands and the client Lua that sends them. Skimmed (physics math, reflection
  on game objects): the other ~50 Java files. 67 Java files, 11832 lines in total. `docs/` was not read.

## Jars

| Path (Workshop item) | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `mods/LabVehiclePhysics/42/media/java/LabVehiclePhysics.jar` | `69eed98e07a9867cb8b7516ecbeb2491d43c9828f4d6c1460badd37a773850a8` (from `CHECKSUMS.md`, reproduced locally) | 93 | **1 hard**, 50 soft | all classes in source |

**Reproducible.** `CHECKSUMS.md` lists for 1.0.5: `LabVehiclePhysics.jar` 93 classes `69eed98e…50a8`,
`LabRagdollMP.jar` 12 classes `41d1ed78…8052` (also 1.0.4 and 1.0.3; "versions before 1.0.3 were not built
reproducibly"). Following `build.sh` step by step by hand (its javac/jar commands, not the script) with Microsoft
OpenJDK 17.0.19 for the main code and the packing and Temurin 25.0.5 for `NativePatch` gave **exactly these two
hashes**. Microsoft OpenJDK 17.0.21 (what `microsoft-17` gives today) also gives exactly these hashes. javac 25 with
`--release 17` does **not**: 40 of the 93 classes differ, so the main code needs a real JDK 17.

**Not verified here:** the jar in the Workshop item itself (no Steam download was made). The Workshop item was last
updated 2026-10-13 11:01 UTC, four minutes after the v1.0.5 commit, consistent with 1.0.5. CI's `jar-compare`
checks the Workshop jar.

The scan and source check were run on the locally built jar (identical hash).

## Build

`build.sh` (read completely): `javac --release 17 -Xlint:all -cp $ZB_JAR` for all `labvehicle/*.java` except
`NativePatch.java` (with `$JDK17`), then `javac --release 25` for `NativePatch.java` (with `$JDK`), deletes
`DevBuild*.class` and `VehicleService*.class` (lab-only, see below) and packs the jar with `jar --create
--no-compress --date=2026-01-01T00:00:00Z` and its own two-line manifest, entries sorted. The same for
`LabRagdollMP`. A `grep` check that every `@Patch` class name is in `Main.PRELOAD`. Then copies the mod folders and
`workshop/` to `dist/`. Only the ZombieBuddy jar on the classpath (the game is reached through reflection), no
downloads, no other tools. CI's ZombieBuddy 2.3.4 jar has no annotation processors (only a
`java.security.Provider` service file).

Release command (CI only provides `$PZ_GAME_DIR` and `$ZOMBIEBUDDY_JAR`):

```
jdk = "microsoft-17"
command = JDK="$JAVA_HOME_25_X64/bin" JDK17="$JAVA_HOME/bin" ZB_JAR="$ZOMBIEBUDDY_JAR" bash build.sh
```

`$JAVA_HOME` is the release's JDK 17 (actions/setup-java). `$JAVA_HOME_25_X64` is **not** provided by BiteCheck:
it is the Temurin 25.0.5 that the GitHub `ubuntu-22.04` and `ubuntu-24.04` runner images preinstall. If an image
update drops it, `build.sh` stops with "no javac in /bin". Only `NativePatch.class` comes from it.

## What the code does

Real vehicle masses and the physics that follows from them, as ZombieBuddy patches (Byte Buddy advice): 38
patch classes on game methods, almost all working through reflection on constant class/field/method names (the game jar is not on the
compile classpath). `docs/patches.md` lists the patches; the important groups:

- **Masses and tuning** (`VehicleCfg`, `Patch_vehicleMass`, `Patch_vehiclePhysicsInit`, `Patch_vehicleLiveMass`,
  `Patch_enginePower`, `SuspensionHeadroom`, `SuspensionCap`, `Patch_tankCapacity`/`Patch_tankItemCapacity`/
  `Patch_tankWrite`, `LuaRegistry`, `ServerTable`, `LabSettings`): rewrites `VehicleScript` fields `mass`,
  `suspensionStiffness`, `engineForce`, `maxSpeed`, `maxSuspensionTravelCm`, `suspensionRestLength` from three
  layers: built-in data (`42/media/vehicle-physics-defaults.cfg`, presets file next to it), mod authors' Lua tables
  (`LabVehiclePhysics_API.lua`, read from `LuaManager.env`), and the player's `~/Zomboid/vehicle-physics.cfg`
  (singleplayer/server) or the server's table (multiplayer client). Engine/brake force and fuel tank capacity.
- **Hits** (`Patch_onHitByVehicle`, `Patch_getMass`, `Patch_impulseBudget`, `Patch_proneImpulse`,
  `Patch_crushDamage`, `Patch_pushKnockdown`, `TrackFootprint`, `Patch_animalHit*`, `AnimalImpact`,
  `AnimalThrow`, `Patch_animalImpulse`): damage and impulse from speed and reduced mass instead of frame time.
- **Vegetation and trees** (`VegetationDrag`, `Patch_vegetationCap`, `Patch_plantImpulse`, `TreeBreak`,
  `Patch_treeCrash*`).
- **Corpses** (`CorpseSync`, `Patch_deferCorpse`, `Patch_zombieOwnerHold`, `Patch_zombieLanded`,
  `Patch_corpseFollowsRagdoll`, `Patch_catchCorpse`, `Patch_corpsePlacement`, `RemoteRagdoll`,
  `Patch_remoteRagdollUpdate`, `Patch_remoteVehicleContact`): in multiplayer the corpse is created where the
  driver's ragdoll landed.
- **NaN tripwire** (`NanGuard`, `Patch_nan*`): logs NaN writes to `IsoMovingObject.setX/setY`, restores the last
  finite position of vehicles/players, cleans outgoing and drops incoming vehicle physics packets with NaN.
- **Rendering fixes** (`Patch_placeholderModels`, `VehicleDrawCheck`), **turret aim** with Viewpoint
  (`ViewAngle`, `ViewpointCamera`), diagnostics (`HordeReport`, debug log only).
- `Main.main` only logs and preloads the patched classes (constant list) so ZombieBuddy sees them.
- **Safety gate** (`LabGate`): every patch checks that `LabVehiclePhysics` is in `ZomboidFileSystem.getModIDs()`
  (on a client: the server's mod list) or in the `loaded`/`currentGame` `ActiveMods`; rechecked every 2 s. If the
  check itself fails, it returns **true** (fail-open) and logs that.
- `VehicleService` (repair/refuel via a cfg key) and `DevBuild` (marker for verbose logs) are compiled but deleted
  from the Workshop jar by `build.sh`; `Dev.ENABLED` is false without `DevBuild`, so the only call to
  `VehicleService` (in `VehicleCfg`, behind `Dev.ENABLED`) never runs.

## Sensitive APIs

**Hard: native code (`NativePatch`, FFM API).** This is the one finding that needs a trusted reviewer's exception.
On Windows only, when the first vehicle gets physics (`BaseVehicle.createPhysics`) and the safety gate is open,
`NativeBridge` calls `NativePatch.ensure()` by reflection (the class is Java 25, the rest Java 17). It then:

1. `SymbolLookup.libraryLookup("kernel32")`, downcall handles for `GetModuleHandleA` and `VirtualProtect` (constant
   names; on Linux/macOS the lookup fails, the patch is marked failed and `SuspensionCap` caps masses instead);
2. `GetModuleHandleA("PZBullet64.dll")`, the game's already loaded physics library (it loads nothing itself);
3. reads `SizeOfImage` from the PE header (bounds-checked) and copies the image into a Java array;
4. searches the 8-byte double `6000.0` with at least 4 of the 5 other `btVehicleTuning` defaults
   (`5.88 0.83 0.88 500 10.5`) within 256 bytes; refuses if there is more than one match;
5. `VirtualProtect(addr, 8, PAGE_EXECUTE_READWRITE)`, writes the constant `500000.0` (unaligned double) at that
   address, restores the old protection in `finally`, reads the value back.

The address comes only from that search; the written value is a constant; nothing comes from files, Lua or the
network. No other FFM use, no `System.load`. The game files on disk are not changed. Opt-out:
`-Dlabvehicle.noNativePatch=true`. The patch stays in memory for the rest of the process, also after leaving the
world (it is not undone when the gate closes).

**Files (soft).**

- `CoopServerAgent` **writes one file**: `<java.io.tmpdir>/mass-momentum-coop-server.args`
  (`deleteOnExit`), see "Co-op server" below. It reads `<cachedir>/Server/<server name>.ini` (the name is the one the
  player hosts) only to look for its own id in `Mods=`.
- `VehicleCfg` reads `~/Zomboid/vehicle-physics.cfg` (from `user.home`, not the game's cache dir) and
  `vehicle-physics-defaults.cfg` / `vehicle-physics-presets.cfg` next to the jar (`CodeSource` location, two folders
  up) or in `ZomboidFileSystem.getModDir("LabVehiclePhysics")`. Read only, UTF-8 text, parsed as rules. The
  "opens URLs" finding is `CodeSource.getLocation().toURI()` for that path; no URL is opened.

**Reflection (soft, 45 classes).** All `Class.forName` names are string constants (64 distinct across both mods, all `zombie.*`,
`org.joml.*`, `se.krka.kahlua.*`, `viewpoint.FP` and the mod's own `NativePatch`); field and method names are
constants or come from the constant array `VehicleCfg.SCRIPT_FIELDS`. 17 `setAccessible(true)` calls on private game
fields (e.g. `BaseVehicle.engineForce`, `brakingForce`, `breakingObjectsList`, `lastLinearVelocity`,
`VehiclePhysicsPacket` fields, `Hit.damage`, `VehicleScript$Wheel.front/offset`, model/render fields in
`VehicleDrawCheck`), all read or written with physics/render values. `ViewpointCamera` reads public static fields of the Viewpoint mod (`viewpoint.input.Look.yaw`,
`captured`, `viewpoint.core.View.enabled`, `viewpoint.render.MousePick.aim/aimHit`), read only, via context/own/
system class loader. All "method handles" findings are `invokedynamic`: 234 string concatenations
(`StringConcatFactory`) across both jars and the `orElseThrow` lambdas in `NativePatch`; checked in the bytecode.

**Other:** `ManagementFactory.getRuntimeMXBean().getInputArguments()` (the game's own JVM arguments, for the co-op
server), `System.getProperty` for `user.home`, `java.io.tmpdir`, `os.name` and the mod's own `labvehicle.*`
switches. Not present: network sockets/URLs, processes, class loading or `defineClass`, `Unsafe`, threads,
deserialization, obfuscation. One string finding (`'token'`) is a config parser message.

## Co-op server: the mod changes how the game starts the hosted server

`Patch_coopServerName` (`CoopMaster.launchServer`, enter) remembers the server name; `Patch_coopServerAgent`
(`CoopMaster.getGarbageCollector`, exit) replaces the GC flag of the server command line with `@<tmpdir>/mass-
momentum-coop-server.args`. The file holds the original GC flag, the game's own `--enable-native-access`,
`--add-exports`, `--add-opens` arguments and the game's ZombieBuddy agent argument (`-agentlib:zbNative…` or a
`-javaagent:` containing `ZombieBuddy`) with `policy=deny-new` (or the player's `allow-all`/`deny-new`). Only if
`LabVehiclePhysics` is in that server's `Mods=` (or the ini cannot be read). If the game has no ZombieBuddy agent
argument, nothing changes. The README documents this.

Consequences for a reviewer:

- The co-op server process then loads ZombieBuddy and **every Java mod the player approved in ZombieBuddy with
  "remember"**, not only this one. That is ZombieBuddy's policy, not BiteCheck's. With the BiteCheck launcher
  (agent `-agentlib:jsNative`), the code finds no ZombieBuddy argument and leaves the server unchanged.
- The argument file has a **fixed name in the shared temp folder**. On Windows and macOS `java.io.tmpdir` is per
  user. On a multi-user Linux system with a shared `/tmp`, another local user could create that file first (world
  writable) and change its content between the write and the server start, i.e. inject JVM arguments into the
  player's co-op server. Low risk (Linux, multi-user, co-op hosting), but a unique file (`Files.createTempFile`) would
  avoid it.

## Network and multiplayer (CONTRIBUTING step 7)

No sockets. Multiplayer goes through the game's client commands, received by three server Lua handlers
(`OnClientCommand`, module `LabVehiclePhysics`) that call Java via `LabVehiclePhysicsNet`:

| Command | Who may send | What the server does | Checks |
|---|---|---|---|
| `requestTable` | any client | sends the server's `vehicle-physics.cfg` rule lines (comments removed) back to that client | none needed (read only, the same data every client gets) |
| `treeHit` (`x`,`y`,`z`,`force`) | any client **in a vehicle** (driver or passenger) | `IsoTree.toppleTree` if `force` ≥ the tree's resistance | sandbox switch on; tree within max(6, half vehicle length + 3) tiles of the sender's own vehicle; `0 ≤ force ≤ 1.05 × TreeBreak.impactForce(mass of the sender's vehicle, SPEED_MAX = 40)`. No rate limit, no check that the vehicle moves or that the sender drives. |
| `zombieLanded` (`id`,`x`,`y`,`a`) | only acted on for the client that hit that zombie | moves the zombie to `x,y`, lets the deferred death happen there | sender must be `Pending.driver` of that zombie; position not range-checked (by design: the owner can already set any zombie position) |

Server-side patches on incoming game packets: `VehicleHitField.process` (a vehicle hit): when the hitting player
is the vehicle's driver and the hit kills or knocks down a zombie, the server hands the zombie to that driver
(`NetworkZombieManager.moveZombie`) and defers its death up to 300 s until the landing point, the owner's "on
ground" or the owner leaving. Animal hit damage on the server is computed from the packet's hit speed (vanilla kills
any hit animal). `VehiclePhysicsPacket.processServer`: packets with NaN are dropped. Everything else on the server
is driven by the game's own (vanilla-validated) packets.

So the server does act on client commands, with sender checks for corpses and plausibility checks for trees. A
modified client sitting in a heavy vehicle can fell any tree within about 6 tiles of it without moving, as often as
it wants; a modified client that sends vehicle hits can hold zombies' deaths for up to 5 minutes. Both are griefing,
not code execution, and the first can be switched off in the sandbox ("trees").

## Lua-callable surface

`LabVehiclePhysicsNet` (`@Exposer.LuaClass`, any Lua mod can call it): `clientReady`, `serverStamp`,
`serverTable` (the server's rule lines as a Kahlua table), `receiveServerTable(table)` (client: replace the
multiplayer rule layer: affects only that client's own physics), `serverTreeHit(player, table)` and
`serverZombieLanded(player, table)` (server: the two handlers above, so server-side Lua can call them for any player),
`originalMass(name)`, `fuelByMass`, `verbose`, `lookAngle(player)`, `gameLookAngle(player)`, `viewpoint*`
(read Viewpoint's camera), `tableVehicles`, `tablePresets`, `tableDescribe(name, row)` (parse one rule line and
show values). No paths, URLs or class names come from Lua; nothing reaches files, native code or the co-op agent.

## Correctness risks (not security)

- 38 patches on game internals plus reflection on private fields: game updates break features (each patch disables
  itself on error and logs).
- `LabGate` is fail-open: if the mod list cannot be read (e.g. a renamed game method), all patches run, also on a
  server without the mod.
- The in-memory suspension limit stays raised for the whole process (also when the player later joins a server
  without the mod; masses then stay vanilla, so the effect is small). On a Windows dedicated server the library is
  patched too if it is loaded there.
- `NativePatch` writes into a code page of the game's physics DLL. The double-constant search with neighbour check
  and the "more than one match: refuse" rule make a wrong write unlikely; a wrong one would crash the game, not
  leak data.
- `vehicle-physics.cfg` is looked up in `user.home/Zomboid`, ignoring `-cachedir`.
- `NanGuard` hooks `IsoMovingObject.setX/setY` (very hot path; one NaN check per call).

## Things a reviewer should look at

- **Hard finding `native`**: decide on `bcz except --rules native` for `NativePatch` (Windows-only, constant
  value, address from a constrained search in the game's own DLL). Without the exception the release is never
  verified.
- **Co-op server agent**: whether BiteCheck accepts a mod that adds ZombieBuddy (and with it the player's other
  approved Java mods) to the hosted server's JVM; and the fixed temp file name on Linux (suggest
  `Files.createTempFile` upstream).
- The build depends on the runner's preinstalled `$JAVA_HOME_25_X64`; check the first CI run (both runners must
  produce `69eed98e…` and the Workshop jar must match).
- `treeHit` has no rate limit and no "is driving / is moving" check (griefing only).
- Read the skimmed physics files if you want more than "no sensitive API there": they only call game methods by
  reflection with constant names.

## Result

Nothing malicious found. The code does what the README and the Workshop page describe ("No network code", "one file
is written", "native memory: one number in the physics library"), and the jars are reproducible to the hashes in
`CHECKSUMS.md`. It is a powerful mod: an in-memory patch of the game's native physics library (hard finding),
a change to the co-op server's JVM command line, and server handlers for client commands with partial plausibility
checks. Approval needs a trusted reviewer's exception for `native` and a decision on the co-op agent.
