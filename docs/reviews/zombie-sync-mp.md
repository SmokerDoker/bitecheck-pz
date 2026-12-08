# zombie-sync-mp (preliminary review)

- Source: https://github.com/druidqwerty/ZombieSyncMP, tag `v1.1.2` = commit `bc0422079a941295b674c8444ac7e2c4c7006cbc` (2026-11-25)
- License: MIT. Author: druid (druidqwerty). Requires ZombieBuddy (`mod.info`: `require=\ZombieBuddy`, `ZBVersionMin=2.3.4`),
  `versionMin=42.21`. Workshop item 3827946115 (README).
- Release type: published (the jar committed at `42/media/java/ZombieSyncMP.jar` in the release commit)
- Reviewed: 2026-12-08, every Java file of the mod (`42/src/com/druid/zombiesync`, 10 files, 2420 lines; `src/` is a
  byte-identical copy), the two tests (`test/`, 433 lines, not in the jar), `42/media/lua/client/ZombieSyncMP_Options.lua`,
  `42/media/sandbox-options.txt`, the 8 translation JSON files, `mod.info`, `tools/build.sh` and the other repository
  files. `javap -v -p` of all 25 classes compared with the source. Patch targets checked against a local 42.22
  `projectzomboid.jar`.

## Jars

| Path | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `42/media/java/ZombieSyncMP.jar` | `092b05256b7b560670b7d7eaf3e322c656fd4949fc940bd926f8e61697ac6480` | 25 | 0 hard, 7 soft | all classes in source |

The jar was added in the release commit itself (it is in `.gitignore` and force-added; the previous committed jar is from
1.1.0). Manifest: `Implementation-Version: 1.1.2`, `Created-By: 25.0.4.1 (Eclipse Adoptium)`; class version 69
(Java 25), as `tools/build.sh` builds it (`javac --release 25` against `projectzomboid.jar` and `ZombieBuddy.jar`).

**Not rebuilt byte for byte**: no JDK 25 was available for this review. Instead the `javap -v -p` output of every class
was compared with the source: every method and field, every string constant (including the string-concatenation
recipes) and every referenced external class/member appears in the source; the only constant not literally in the
source is `"loaded 1.1.2. "`, the inlined `VERSION` constant. The class files are dated 17:02, the commit 17:21 the same
day. `Engine$1` is javac's switch map for `NetworkVariables.ZombieState`. A reviewer with JDK 25 can confirm with the
command from `tools/build.sh`:
`javac --release 25 -encoding UTF-8 -proc:none -cp "<game>/projectzomboid.jar:<ZombieBuddy 2.3.4 jar>" -d out 42/src/com/druid/zombiesync/*.java`.

## Soft findings

- **files** `Config` (`File`, `FileInputStream`, `FileOutputStream`) and `Engine` (`File`): the config file, see below.
- **lua** `LuaApi`: three global functions, see below.
- **reflection / method handles** in `Config`, `Engine`, `LuaApi`: only `invokedynamic` bootstraps (string concatenation
  in all three, one lambda in `Engine`: `removeIf` on the track map and `forEachTrack`).
- **reflection** in `Players` (`java.lang.reflect.Field` and real method handles), for game-version differences between
  42.21 and 42.22. All names are constants, all lookups go through `MethodHandles.publicLookup()` or `Class.getField`
  (public members only), all are reads:
  `PlayerPacket.getPlayer()`, else public field `player` or `id` of `PlayerPacket` and `getPlayer()` on its type;
  public field `Prediction.z` (byte/short/int, or float/double through the mod's own static `floatFloor`/`doubleFloor`,
  found with `MethodHandles.lookup()` on its own class); `IsoPlayer.isClimbingLadder()` /
  `isClimbingDownLadder()` (optional, 42.22+). No `setAccessible`, no private access, no `Class.forName`.

## What the code does

Client-side smoothing of remote zombies (and, since 1.0.2, other players) in multiplayer. ZombieBuddy patches
(`me.zed_0xff.zombie_buddy.Patch`, the ZB 2.x package), all forwarding to `Engine` / `Players`:

| Patch target | Advice | Effect |
|---|---|---|
| `PlayerPacket.set` | exit | owner: stamps the send time into the low 16 bits of `prediction.direction` |
| `PlayerPacket.processClient` | enter | receiver: buffers another player's position |
| `IsoPlayer.postupdate` | enter | receiver: sets next x/y of another player's copy from the buffer |
| `VehicleManager.clientUpdate` | enter | once per frame: send period, cleanup, stats, forced player updates |
| `ZombieSynchronizationPacket.parse` | exit | re-applies the shortened zombie send period after the server resets it |
| `ZombiePacket.set` | exit | owner: stamps the send time into the low 16 bits of `dirAngleRads` |
| `NetworkZombieAI.parse` | enter + exit | receiver: buffers the zombie update, then undoes vanilla's facing snap and 3-tile teleport while the buffer drives the zombie |
| `IsoZombie.postupdate` | enter | receiver: moves a remote zombie along the buffered path (or places it on its pose when stuck) |
| `NetworkZombieSimulator.becomeLocal/becomeRemote` | exit | drops the buffer when the owner changes |
| `IsoZombie.getShouldAttack` | exit, return replaced | remote zombie attacks while the owner reports state `Attack` |
| `IsoZombie.isFacingTarget` | exit, return replaced | remote zombie counts as facing its target while the owner's zombie bites |
| `IsoZombie.setEatBodyTarget` | enter, `skipOn` | a remote zombie may only start eating when the owner's `EatBody` packet says so |
| `GameClient.receiveEatBody` | enter + exit | marks that an `EatBody` packet is being handled |

- `Track` (675 lines) is the snapshot buffer: Catmull-Rom interpolation, limited prediction, a spring for corrections,
  stall handling. Pure math, imports only `java.util.ArrayDeque`/`Arrays`; skimmed.
- `Stamp`: 10 bits of server time (4 ms units) + 6 check bits tied to the zombie/player id in the low 16 mantissa bits
  of a float angle; the angle changes by less than one degree. Receivers without the mod read a slightly different angle.
- `Prof`: optional CPU timing per hook (`profile=true`), logged with the stats. `Sample`: one snapshot.
- Send rates: the zombie send timer `GameClient.sendZombieTimer` goes from vanilla's 200 ms to 50 ms (within an upload
  budget, default 256 KB/s, recomputed every second from the number of zombies this client simulates); while another
  player is near, `needToUpdate()` forces the local player's `PlayerPacket` every 100 ms. Both go back to vanilla when the
  mod is off or fails.
- Every hook catches `Throwable`; the first error switches the mod off ("vanilla sync until restart") and restores the
  200 ms timer.

Bytecode references outside the game, ZombieBuddy and Kahlua: `java.util` (incl. `concurrent.atomic.LongAdder`),
`java.io` file streams (config only), `java.nio.charset`, `java.lang.invoke` / `reflect.Field` (above),
`System.getProperty` (`user.home`, fallback only), `System.out` (fallback logging). No network, process, native,
class-loading, `Unsafe` or thread code; no obfuscation.

## Files

`Engine.configFile()`: `<ZomboidFileSystem.instance.getCacheDir()>/ZombieSyncMP.properties`, falling back to
`<user.home>/Zomboid/ZombieSyncMP.properties`. The name is a constant. `Config.loadOrCreate` reads it as `Properties`
(every key goes through `Config.set`, which knows a fixed list of keys and clamps every number) or writes it with the
defaults; it is rewritten once when an old 1.0 file is upgraded. `mkdirs` only for that directory. Runs once from
`Main.main` (also on a server that loads the mod, where nothing else happens). No other file access.

## Lua and other files

- `LuaApi` (`@LuaMethod`, global): `ZombieSync_status()` (status text), `ZombieSync_get(key)`, `ZombieSync_set(key,
  value)`. `set` only accepts the fixed keys in `Config.set`, with clamped ranges (e.g. `sendIntervalMs` 20-200,
  `sendBudgetKBps` 8-4096). No path, class name or command comes from Lua. Any Lua mod can change these settings.
- `ZombieSyncMP_Options.lua`: Options > Mods page (`logStats`, `statsIntervalSec`) and applying the host's sandbox
  options (`SandboxVars.ZombieSyncMP`) through `ZombieSync_set`, re-checked every 2 s in `OnTick`. No file access, no
  `sendClientCommand`/`sendServerCommand`, no `require`, no URLs, no `loadstring`.
- `sandbox-options.txt`: 8 options on page `ZombieSyncMP`. Translation JSON files: text only.
- Other files: README (EN/RU/CN), LICENSE, `.github/FUNDING.yml` (Boosty link), `docs/` images and a note on the cover
  art, `.gitignore`, `tools/build.sh` (javac/jar, then copies the jar, Lua and `src/` into `dist/` and runs the offline
  simulator; no downloads). The Workshop item therefore also ships the source in `42/src/`. There is no `common/`
  folder in the repository; `build.sh` creates an empty one in `dist/`.

## Multiplayer

No new packet types, no `OnClientCommand`/`OnServerCommand` handlers, nothing the server acts on. Everything is gated on
`GameClient.client` (the stamp writers also check `!GameServer.server`); on a server the mod only writes its config.
What changes on the wire, from a client with the mod: the low 16 bits of two float angles (`ZombiePacket.dirAngleRads`,
`PlayerPacket.prediction.direction`), zombie updates up to 4x as often and player updates every 100 ms near other
players. Receivers trust the owner's data as vanilla does (positions, zombie `realState`); the stamp only sets the
playback delay (rejected if its age does not fit). The trust surface does not grow: a lying client could already send
arbitrary positions.

## Correctness vs security risks

Correctness (not security): it changes how remote zombies attack, face and eat on each client; the higher send rates
cost upload and server bandwidth (the budget caps the zombie part); `setEatBodyTarget` has two overloads and the advice
binds `@Argument(2)` (the author relies on ZombieBuddy patching only the 3-argument one); the patch targets and public
members are game-version dependent (all exist in 42.22; on a mismatch the mod switches itself off).

## Things a reviewer should look at

- Rebuild with JDK 25 to confirm the committed jar byte for byte (see above); this review only compared `javap` output.
- That the Workshop item's jar (3827946115, `mods/ZombieSyncMP/42/media/java/ZombieSyncMP.jar`) is this committed jar
  (not checked: the item is not installed here).
- Whether a server running anti-cheat accepts the higher player/zombie packet rates (server kicks would be a
  correctness issue).
- `getShouldAttack`/`isFacingTarget` follow the owner's state: confirm that on the receiving client this only affects the
  animation, not damage to the local player.

## Result

Nothing suspicious. The code does what the README says: client-side interpolation, higher send rates and a time
stamp hidden in an angle. Only file access is its own config file in the Zomboid cache folder; reflection is public,
constant and read-only; no network beyond the game's own packets.
