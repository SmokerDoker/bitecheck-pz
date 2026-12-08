# smooth-ride (preliminary review)

- Source: https://github.com/druidqwerty/SmoothRide, tag `v1.1.1` = commit `818b9246f964eb6a14b7d150115223140145ab2e` (2026-11-25)
- License: MIT. Author: druid (druidqwerty). Requires ZombieBuddy (`mod.info`: `require=\ZombieBuddy`, `ZBVersionMin=2.3.4`),
  `versionMin=42.21`. Workshop item 3827367565 (README).
- Release type: published (the jar committed at `42/media/java/SmoothRide.jar` in the release commit)
- Reviewed: 2026-12-08, every Java file of the mod (`42/src/com/druid/smoothride`, 8 files, 1802 lines; `src/` is a
  byte-identical copy), the four tests (`test/`, 1592 lines, not in the jar), `42/media/lua/client/SmoothRide_Options.lua`,
  `42/media/sandbox-options.txt`, the translation JSON files, `mod.info`, `tools/build.sh` and the other repository files.
  `javap -v -p` of all 14 classes compared with the source. Patch targets and reflected fields checked against a local
  42.22 `projectzomboid.jar`.

## Jars

| Path | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `42/media/java/SmoothRide.jar` | `d2d8626e5aca5c8bcd24228d280ad27d8ed3ce88cabcec670448a6651a809390` | 14 | 0 hard, 8 soft | all classes in source |

The jar was added in the release commit itself (force-added past `.gitignore`; the previous committed jar is from 1.1.0).
Manifest: `Implementation-Version: 1.1.1`, `Created-By: 25.0.4.1 (Eclipse Adoptium)`; class version 69 (Java 25), as
`tools/build.sh` builds it (`javac --release 25` against `projectzomboid.jar` and `ZombieBuddy.jar`).

**Not rebuilt byte for byte** (no JDK 25 available here). The `javap -v -p` output of every class was compared with the
source: every method and field, every string constant and concatenation recipe and every referenced external
class/member appears in the source; the only constant not literally in the source is `"loaded 1.1.1. "`, the inlined
`VERSION`. Class files dated 16:59, commit 17:21 the same day. A reviewer with JDK 25 can confirm with
`javac --release 25 -encoding UTF-8 -proc:none -cp "<game>/projectzomboid.jar:<ZombieBuddy 2.3.4 jar>" -d out 42/src/com/druid/smoothride/*.java`.

## Soft findings

- **files** `Config` (`File`, `FileInputStream`, `FileOutputStream`), `Engine` (`File`), `Trace` (`File`,
  `FileOutputStream`): the config file and the optional CSV trace, see below.
- **lua** `LuaApi`: three global functions, see below.
- **reflection / method handles** in `Config`, `LuaApi`, `Trace`: string concatenation (`StringConcatFactory`) only.
- **reflection** in `Engine` (`MethodHandles`, `VarHandle`, `java.lang.reflect.Constructor`, `Method`). All names are
  constants; nothing comes from Lua, files or the network:
  - `MethodHandles.privateLookupIn(VehicleInterpolationData)` + `findVarHandle` for its 18 protected fields (`time`,
    `x`/`y`/`z`, `qx`..`qw`, `vx`..`vz`, `engineSpeed`, `throttle`, `wheelsCount`, the four wheel arrays): only `get`, to
    copy each incoming snapshot into the mod's own buffer.
  - `privateLookupIn(BaseVehicle)`: private `networkUpdated` (read) and private final `limitPhysicSend` (read the
    `UpdateLimit` object, then call its public `setUpdatePeriod`).
  - Self test, once on the first in-game frame: `VehicleInterpolation.class.getDeclaredConstructor()` +
    `setAccessible(true)` + `newInstance()` (package-private no-arg constructor) creates a private, unused
    interpolation object; `getMethod("interpolationDataGet", float[], float[], VehicleInterpolation)` + `invoke` on it
    with two scratch arrays checks that the mod's override of that method works. If anything fails, remote vehicles
    stay on vanilla interpolation.
  - Resolved lazily; if a field is missing ("game build does not match") the mod stays off.

## What the code does

Client-side smoothing of remote vehicles in multiplayer. ZombieBuddy patches (`me.zed_0xff.zombie_buddy.Patch`):

| Patch target | Advice | Effect |
|---|---|---|
| `VehicleInterpolation.interpolationDataAdd` | enter, `skipOn` | buffers every snapshot of a remote vehicle in `Track`; skips vanilla only for a server position echo that would make the car stutter |
| `VehicleInterpolation.interpolationDataGet(float[], float[], VehicleInterpolation)` | enter `skipOn` + exit, return replaced | writes the remote vehicle's pose for this frame into the game's output arrays from `Track` |
| `VehicleInterpolation.clear` | enter | clears the buffer |
| `BaseVehicle.updatePhysicsNetwork` | exit | driver: shortens the physics send period from 150 ms (moving) to `sendIntervalMs` (default 33 ms) |
| `VehicleUpdatePacket.parse` | enter + exit | marks snapshots that come from the server's own update packet |
| `VehicleManager.clientUpdate` | enter + exit | per frame: reflection setup, self test, stats; trace lines |

- `Track` (808 lines): snapshot buffer with adaptive delay, Hermite/curve interpolation, prediction during server
  hitches, blended corrections. Pure math (`java.util.ArrayDeque`/`Arrays`); skimmed. `Sample`: one snapshot.
- Every hook catches `Throwable`; the first error switches the mod off ("vanilla sync until restart").
- `updatePhysicsNetwork` is only called by the game on the client that has authority over the vehicle
  (`GameClient.client && hasAuthorization`, checked in the 42.22 bytecode), so the send-rate change is driver-side only.

Bytecode references outside the game, JOML, ZombieBuddy and Kahlua: `java.util`, `java.io` file streams and
`BufferedWriter`, `java.text.SimpleDateFormat`, `java.nio.charset`, `java.lang.invoke` / `reflect` (above),
`System.getProperty` (`user.home`, fallback only). No network, process, native, class-loading, `Unsafe` or thread code;
no obfuscation.

## Files

- Config: `Engine.configFile()` = `<ZomboidFileSystem.instance.getCacheDir()>/SmoothRide.properties`, falling back to
  `<user.home>/Zomboid/SmoothRide.properties`. Read as `Properties`, every key goes through `Config.set` (fixed keys,
  clamped numbers), or written with defaults (once more when upgrading a 1.0 file). Runs once from `Main.main`.
- Trace (off by default, `trace=true`): `<cache dir>/Logs/SmoothRide_trace_<yyyy-MM-dd_HH-mm-ss>.csv`, created on the
  first trace line, appended every frame (vehicle id, position, timestamps, mode), flushed once a second. No size limit;
  only on while `trace` is true.

No other file access.

## Lua and other files

- `LuaApi` (`@LuaMethod`, global): `SmoothRide_status()`, `SmoothRide_get(key)`, `SmoothRide_set(key, value)`. `set`
  only accepts the fixed keys of `Config.set` with clamped ranges (e.g. `sendIntervalMs` 16-150). Any Lua mod can
  switch `trace` on, which makes the client write the CSV above (fixed folder and name, can grow over a long session).
- `SmoothRide_Options.lua`: applies the host's sandbox options (`SandboxVars.SmoothRide`, 4 options) or the startup
  values through `SmoothRide_set`, re-checked in `OnTick`. No file access, no client/server commands, no `require`, no
  URLs, no `loadstring`.
- Other files: README (EN/RU), LICENSE, `.github/FUNDING.yml` (Boosty link), `docs/` images and cover note,
  `.gitignore`, `tools/build.sh` (javac/jar, copies jar, Lua and `src/` into `dist/`, runs the offline simulators; no
  downloads). `test/AgentTest.java` is an in-process integration test run with the ZombieBuddy agent; not in the jar.

## Multiplayer

No new packet types and no command handlers. On a server the mod only writes its config (`receiverActive` needs
`GameClient.client`; the send-rate hook only runs on the authorized client). On the wire: the driver's client sends
vehicle physics up to ~4.5x as often (33 ms instead of 150 ms while moving). Receivers use the same snapshots as vanilla,
only interpolated differently; they trust the driver's data as vanilla does. The trust surface does not grow.

## Correctness vs security risks

Correctness only: the more frequent physics packets cost upload and server bandwidth; the interpolation override
replaces how every remote vehicle is drawn (guarded by the self test and the error switch); patch targets and the
reflected private fields are game-version dependent (all present in 42.22).

## Things a reviewer should look at

- Rebuild with JDK 25 to confirm the committed jar byte for byte; this review only compared `javap` output.
- That the Workshop item's jar (3827367565, `mods/SmoothRide/42/media/java/SmoothRide.jar`) is this committed jar (not
  checked: the item is not installed here).
- The trace file can be switched on by any Lua mod and has no size cap (disk use, not a security issue).
- Server-side impact of the higher physics rate on busy servers / anti-cheat.

## Result

Nothing suspicious. Client-side vehicle interpolation and a higher driver send rate, as the README says. File access is
limited to its config file and an opt-in CSV trace in the Zomboid cache folder; reflection uses constant names on
game vehicle classes, reads only (plus the send-period setter and a self test on a private object).
