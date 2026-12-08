# viewpoint-source-movement (preliminary review)

- Source: https://github.com/ranoutofnames/ViewpointSourceMovement, tag `42.22-fix` = commit
  `e271212497e000fa3f420d4feec80bcf57564c5f` (2026-11-10). The older tag `42.21-legacy` =
  `d737eac` (for game 42.21) is not part of this release.
- License: MIT. Author: ranoutofnames (the Workshop page also lists a co-creator).
  `mod.info`: `id=ViewpointSourceMovement`, `require=\ZombieBuddy,\Viewpoint`, `versionMin=42.21`,
  `ZBVersionMin=2.3.0`, `javaJarFile=media/java/SourceMovement.jar`, `javaPkgName=sourcemove`.
  Client and (optionally) server: the server-side Java part relaxes the multiplayer anti-cheat.
- Release type: workshop (Workshop item 3811141563, jar rebuilt from source by CI). No jar is
  committed (`.gitignore` excludes it), so `published` is not possible.
- Reviewed: 2026-12-08. Completely: the entry points and every file with network, server, file,
  reflection or Lua surface (`Main`, `Log`, `LuaApi`, `Net`, `Server`, `Remote`, `Cfg`, `Sandbox`,
  `Viewpoint`, `ModAnims`, all 30 `Patch_*` classes, the reflection sites in `Floors`, `Mover`,
  `Zombies`), both Lua files (180 + 135 lines), `sandbox-options.txt`, `mod.info`, `build.sh`,
  `.gitignore`, `server/StartSMTestServer.bat`. Skimmed for APIs (grep for files, network,
  processes, reflection, world changes): the physics and collision logic (`Mover`, `Props`, `Wire`,
  `Collide`, `Ledges`, `Floors`, `Ramps`, `Rails`, `Rides`, `Windows`, `Water`, `Barbs`, `Landing`,
  `Zombies`, `Status`, `JumpCam`, `Physics`). 57 Java files, 5330 lines in `src/sourcemove`.
  `tools/WeaveCheck.java` (243 lines, a build-time check that loads the game, ZombieBuddy and
  Viewpoint jars in a `URLClassLoader` to verify the patches), `tools/gen_jump_anims.py` and
  `test/sourcemove/PhysicsTest.java` are build tooling, not shipped, and only grepped. 182
  AnimSets XML files (jump animation nodes) and three `Sandbox.json` translations are data.

## Jars

No jar in the repository. Local check build (not the CI build): Temurin 25.0.5,
`javac --release 17 -proc:none` against `projectzomboid.jar` (current local Steam install) and
ZombieBuddy 2.3.4, then `jar --date` with sorted entries:

| Path | SHA-256 (local build) | Classes | Scan | Source check |
|---|---|---|---|---|
| `mod/ViewpointSourceMovement/42/media/java/SourceMovement.jar` | `76f2b3f6f69740f7a0d386ebd53b141cb229d46c679ec73fe6c436e131eb05c9` | 64 | 0 hard, 17 soft | all classes in source |

Two local builds gave the same hash. The source compiles **without Viewpoint.jar**: no source file
imports a `viewpoint.*` class; `Viewpoint.java` reaches Viewpoint by reflection. Viewpoint.jar is
needed only by the author's `tools/WeaveCheck.java` step in `build.sh`, which the release command
below does not run. The game jar is class version 69, so the build needs JDK 25 (the author's
`build.sh` also uses JDK 25 with `--release 17`).

The Workshop jar itself could not be compared here (it is not installed locally). CI does that
(`bcz jar-compare`).

## Build

`build.sh` is not usable in CI (Windows `;` classpath separators, it runs the repository's
`PhysicsTest` and `WeaveCheck` code, and needs Viewpoint.jar). The release uses its own one-line
command that does the same compile and packaging step and runs no code from the repository:

```
mkdir -p build/classes mod/ViewpointSourceMovement/42/media/java
javac --release 17 -proc:none -nowarn -cp "$PZ_GAME_DIR/java/projectzomboid.jar:$ZOMBIEBUDDY_JAR" -d build/classes src/sourcemove/*.java
cd build/classes && jar --create --date=2026-11-10T00:00:00Z --file ../../mod/ViewpointSourceMovement/42/media/java/SourceMovement.jar $(find sourcemove -name '*.class' | LC_ALL=C sort)
```

`-proc:none`: no annotation processors from the classpath. Entries sorted and dated so that both
runners produce the same jar.

## What the code does

Source-engine movement (acceleration, air strafing, bunny hopping, jump, trimping on slopes and
stairs, standing on fences, rails, props and car roofs, jumping through or crashing through
windows, water, barbed wire, zombie pull-downs) for the local player while Viewpoint's camera is
on (`fpOnly`, default). ZombieBuddy patches, all with constant targets:

- Movement and collision of the local player (`IsoPlayer.updateMovementFromInput`,
  `IsoGameCharacter.doDeferredMovement` (skip), `IsoMovingObject.checkHitWall` (skip),
  `IsoGridSquare.testCollideAdjacent`, `shouldIgnoreCollisionWithSquare`,
  `PolygonalMap2.resolveCollision`, `IsoMovingObject.postupdate`, `doStairs`,
  `handleSlopedSurface`, `getHeightAboveFloor`, `isFalling`, `updateFalling`, `DoLand` (skip),
  `fallenOnKnees` (skip), `dropHandItems` (skip), `IsoPlayer.getGlobalMovementMod`). Each handler
  checks `o == Mover.self && Mover.owned` (the local first player) or, for other players, a fresh
  relayed report (`Remote.active`).
- Sound: `DoFootstepSound` (skip), `ParameterFootstepMaterial(2).calculateCurrentValue`.
- Zombies: `AttackState.triggerPlayerReaction`, `IsoZombie.getShouldAttack` (a raised player
  within `zombieReach`, default 0.45 levels, is treated as at the zombie's height for the attack
  check: vanilla's 0.2 made any jump safe), `PathFindBehavior2.pathToCharacter`,
  `IsoObject.getThumpableFor` / `IsoObject.Thump` (zombies thump the prop you stand on).
- Vehicles: `BaseVehicle.testCollisionWithCharacter` (no hit for a player standing on the roof).
- Network: `NetworkPlayerAI.set` (prediction from the mod's velocity), and on the server
  `AntiCheatNoClip.validate`, `AntiCheatSpeed.validate`, `GameServer.initClientCommandFilter`
  (see Multiplayer).
- World changes on the client go through normal game calls: `IsoWindow.smashWindow()` when
  crashing through a closed window, `setScratchedWindow`, barbed wire `addHole`/`setCut`,
  `Stats.remove(ENDURANCE)` per jump, `WorldSoundManager.addSound` on landing.
- Settings: Mod Options pushed from Lua (`Cfg.enabled`, `fpOnly`, `jumpAnim`, `wheelJump`,
  `wireHud`, `jumpKey`); 32 Sandbox options read live from `SandboxOptions`.

**Reflection** (constant names only): `IsoGameCharacter.isOnGround` (read),
`PathFindBehavior2.chr` (read), the private `character` field of the footstep parameter classes
(`Floors$1`, a `ClassValue`), and Viewpoint: `viewpoint.core.View.enabled` (read),
`viewpoint.input.Controls.eyeX/Y/Z` and `viewpoint.core.Frame.eyeX/Y/Z` (read and written:
"jump camera stabilization", currently off: `Cfg.stableJumpCam = false`),
`viewpoint.input.Controls.MODEL` (`get`/`set(int)`/`enabledWhen`): holds Viewpoint's movement
model on "Strafe" while the mod drives and restores the player's choice afterwards.

**Files:** only `ModAnims`: `java.io.File(path).getCanonicalPath()` on the paths of loaded animation
node assets and on `ZomboidFileSystem.getMediaRootFile()`, to tell nodes from other mods from
the game's own. Nothing is read or written. `Log` prints to stdout only.

**Not present:** network outside the game's client/server commands, processes, native code, class
loading, `Unsafe`, deserialization, obfuscation, threads.

## Lua surface

`LuaApi` registers 11 global functions (`@LuaMethod(global = true)`): `SourceMove_setBool(key, v)`
and `SourceMove_setNumber(key, v)` (fixed keys; unknown keys are logged), `SourceMove_clientCommand`
(feeds a server command into `Net.onServerCommand`), `SourceMove_reset`, `SourceMove_serverStart`,
`SourceMove_isProp(obj)` (`obj.getClass() == IsoObject.class`), `SourceMove_serverHello(player)`,
`SourceMove_serverState(player, d)`, `SourceMove_speed`, `SourceMove_drawWire(x, y)`,
`SourceMove_status`. No path, URL or class name from Lua. On a client, any Lua can call them; the
server functions there only change client-side bookkeeping.

Lua files: `client/SourceMovement.lua` (Mod Options page, sends `hello` every 3 s, later 15 s,
until the server answers `welcome`; forwards `OnServerCommand` of module `SourceMovement` to Java;
speed/debug/wire overlays) and `server/SourceMovement_Server.lua` (runs only if `isServer()`).
No file access, no `loadstring`, no URLs.

## Multiplayer (CONTRIBUTING step 7)

Client commands (module `SourceMovement`), handled in `SourceMovement_Server.lua`. The `player`
argument comes from the game's `OnClientCommand` (the connection's own player), so a client can
only speak for itself; the server never takes a player id from the client.

| Command | Sent by | What the server does |
|---|---|---|
| `hello` | client Lua, until answered | `SourceMove_serverHello(player)` registers the sender as a mod user (Java `Server.players`), answers `welcome` (`d = "java"` if the Java side is loaded) |
| `s` (`d` <= 64 chars: `z;vz;flags;animSpeed;landKind[;vehicleId;localX;localY]`) | client Java, on state changes and every 66 ms to 1 s | `SourceMove_serverState(player, d)`: parses `z`, `vz`; rejects non-finite values and `abs(z - serverZ) > 2`; clamps `vz` to `maxLaunchSpeed*1.05+0.2`; keeps the apex for 2 s. Then relays `d` with the sender's online id to every player within 70 tiles (`sendServerCommand`). No rate limit. |
| `brk` (`d` <= 160 chars: `x;y;z;index;sprite`) | client Java, when a zombie thumps the prop the player stands on | if Sandbox `propBreak` (default on): at most every 500 ms per player; the player must be on that level within 1.5 tiles; the square must be solid; not in a safehouse the player is not allowed in; the object must be exactly `IsoObject` (not thumpable, door, window, generator, ...); a zombie within 2 tiles. Then spills the object's containers onto the floor and removes it (`transmitRemoveItemFromSquare`), plus a world sound. |

**What a lying client can make the server do** (only with the mod's Java loaded on the server;
without it the vanilla anti-cheat runs unchanged):

- **Anti-cheat relaxed for itself.** Any client that sends `hello` (no proof that it runs the
  mod) gets:
  - `AntiCheatSpeed`: a rejected on-foot move is accepted up to the Sandbox `mpSpeedLimit` (default
    60 tiles/s, vanilla's limit is about 20); with `mpSpeedLimit = 0` the speed check is off for
    that player. Vehicles still use the vanilla verdict.
  - `AntiCheatNoClip`: a rejected move is accepted if `Server.crossingOk` finds that the claimed
    jump apex clears every edge on the line. The apex comes from the client's own `s` report and is
    only bounded by `|z - serverZ| <= 2` and the `vz` clamp (which, with `trimp` on, includes
    `mpSpeedLimit / LEVEL_M`). Full walls, closed doors and closed windows count as 1.0 level high
    (`Ledges.FULL`), so a reported apex about 0.83 levels above the floor lets the move through.
    Moves are still capped to at most one level up and to `cap * seconds + 2` tiles. In effect a
    modified client can walk through walls and closed doors (also into buildings and safehouses)
    on a server that runs this mod. That is a cheating/integrity problem for server admins, not a
    risk to the player's computer.
- **Prop removal.** A client can claim thumps and remove plain `IsoObject` props (with their
  container contents dropped on the floor) on solid squares next to it whenever any zombie is
  within 2 tiles, outside safehouses it is not allowed in. Whether player-placed furniture is a
  plain `IsoObject` (then it could be destroyed this way) should be checked.
- **Relay amplification.** Every `s` is forwarded to all players within 70 tiles without a server
  rate limit.
- **cmd.txt.** `Server.quietCommandLog` adds `-SourceMovement.s` to the parsed client command
  filter (only in memory, the server ini is restored), so the state stream does not appear in the
  admin's `cmd.txt`. `hello` and `brk` are still logged. `Patch_CommandFilter` re-applies this
  after `/reloadoptions`.

**What a lying client can make other clients do** (`Remote.onState`): show its player at a
reported height (bounded to 2.5 levels from the vanilla position), play its jump/landing sounds
and animation (animation speed is not clamped), skip vanilla fall handling for it, and, when it
claims to ride a vehicle, place it at an unbounded offset from any vehicle id on the receivers'
screens. On receivers' clients it is also not hit by cars while "on the roof". All visual or
movement state of the sender's own character; nothing reaches files, code or other players'
characters.

## Correctness notes (not security)

- 30 patches on movement, collision, falling, zombies and anti-cheat internals of 42.22, several
  skipping the original method. Very version-sensitive; the author already needed a separate
  build for 42.21. A game update can break movement or desync in multiplayer.
- `Viewpoint.holdStrafe` changes Viewpoint's movement model while active and gives it back; if the
  game exits mid-session, Viewpoint may keep "Strafe" (if it persists that setting).
- The server trusts client height reports by design (the anti-cheat "can't see jumps"); servers
  with honest players work as intended.

## Soft findings (local build)

- `files` (1): `ModAnims`, `java.io.File` canonical paths only, as above.
- `lua` (1): `LuaApi`, the 11 `@LuaMethod` functions above.
- `reflection` (15 classes): `Field` in `Floors`, `Floors$1`, `Mover`, `Zombies`, `Viewpoint`
  (+`Method`, `Class.forName`), all constant names as above. The "method handles" entries are
  `invokedynamic` bootstraps only: `StringConcatFactory` in `Collide`, `Floors`, `Log`, `LuaApi`,
  `Mover`, `Net`, `Props`, `Server`, `Status`, `Viewpoint`, `Windows`, `Wire`, `Zombies`;
  `LambdaMetafactory` in `Remote` and `Server` (`computeIfAbsent`, the `gridWalk` callback),
  `Viewpoint` (`BooleanSupplier`) and `Wire`. Checked with `javap -v -p`.

## Things a reviewer should look at

- **Workshop item status.** 3811141563 "Source Movement for Viewpoint (Bhop)" (updated
  2026-11-10, matching this commit; its description links this repository). When fetched without a
  Steam login, the page showed "removed ... violates Steam Community & Content Guidelines"; the same
  notice appeared for Viewpoint and ZombieBuddy, so this may be a fetch artifact. If the item is
  really gone, CI cannot download it and the release cannot be checked.
- **`workshop_artifacts` path is a guess**: `mods/ViewpointSourceMovement/42/media/java/SourceMovement.jar`
  (folder name from the repository and `build.sh --deploy`). The first CI run will show it.
- **Byte identity with the Workshop jar** depends on the author's javac (Oracle JDK 25, patch
  version unknown) and on game constants inlined at compile time (e.g.
  `FallingConstants.IsoFallAcceleration`) being the same in CI's current game jar as in 42.22.
- The MP trust issues above: whether "relaxes the anti-cheat for any client that says hello" is
  acceptable must be stated in the review notes; server admins should know it.
- Is player-placed furniture a plain `IsoObject` (then `brk` can remove it near zombies)?
- Version `42.22-fix` is the tag name (it names the game version, not a mod version).

## Result

Nothing malicious: no file writes, network, processes, native code or dynamic code; reflection only
into fixed game and Viewpoint fields. The real issue is multiplayer trust: with the mod on the
server, any client can relax the server's speed and no-clip checks for itself (walls and closed
doors included) and remove plain props near zombies, because the server believes the client's
reported jump height. Approve only with that stated clearly, or ask the author to bound the
server side (e.g. no `FULL` crossings, a smaller `z` tolerance, a rate limit on `s`).
