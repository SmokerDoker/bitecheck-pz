# download-unstuck (preliminary review, no registry entry)

- Source: https://github.com/druidqwerty/DownloadUnstuck, tag `v2.1.2` = commit `6ce3965c31a1d699ecc965a08644d7117ad40878` (2026-11-25)
- License: MIT (LICENSE; see "Game code in the repository" below). Author: druid (druidqwerty). Mod id `HostUnstuck`,
  jar `media/java/HostUnstuck.jar`, `versionMin=42.21`, `ZBVersionMin=2.3.4`; ZombieBuddy is optional (no `require=`;
  without it only the Lua part runs). Workshop item 3829163351 (README).
- Release type: none proposed. **No registry files were created**, see "Blockers".
- Reviewed: 2026-12-08, every Java file (`src/com/druid/hostunstuck`, 12 files, 1381 lines; `src/zombie`, 3 files,
  1220 lines), the tests (`test/`, not in the jar), the three Lua files (764 lines), `mod.info`, `tools/build.sh` and the
  other repository files. No jar is committed and none was built (the build script must not be run, and no JDK 25 was
  available), so there is no scan of a real jar: the findings below are predicted from the source and the scanner rules.
  The vanilla `CoopMaster.launchServer` and the shadowed classes were compared with a local 42.22 `projectzomboid.jar`
  via `javap`.

## Key check: game classes in the jar

Yes. `src/zombie/` holds three game classes:

| File | Origin | Change |
|---|---|---|
| `zombie/savefile/PlayerDB.java` (606 lines) | header "Decompiled with CFR 0.152" | `PlayerData.set`: the save buffer may grow to `NetworkBufferSize.bytes()` (default 64 MB, 2-1024) instead of the vanilla cap |
| `zombie/savefile/ServerPlayerDB.java` (400 lines) | header "Decompiled with CFR 0.152" | `NetworkCharacterData(IsoPlayer, ...)`: same, for the network-character buffer |
| `zombie/network/GameServerWorkshopItems.java` (214 lines) | rewritten; "the item query and the tail are the game's code" | `Install` runs the mod's `Downloader` instead of the vanilla loop |

`tools/build.sh` compiles them with the rest, checks that exactly 8 classes landed under `zombie/`
(`GameServerWorkshopItems`, `$ItemQuery`, `PlayerDB`, `$IPlayerStore`, `$PlayerData`, `$SQLPlayerStore`,
`ServerPlayerDB`, `$NetworkCharacterData`), and **moves them into the jar as
`com/druid/hostunstuck/shadows/zombie/**/<Name>.class.bin`**. So the jar contains no `zombie/*.class` entry, and CI's
check at the time of this review (it compared `.class` entry names with the game jar) would not have failed, but the jar
carries 8 compiled game classes under another name. CI now finds game classes by content (`bcz game-classes`), so this
build fails, and the scanner reports each of them as a hard `hidden-class` finding. `build.sh` also copies `src/zombie` (the decompiled source) into the Workshop item (`42/src/`).

Method names and string literals of the two decompiled copies match the local 42.22 classes (no added SQL, paths or
strings; the only foreign reference is `NetworkBufferSize.bytes()` at `PlayerDB.java:555` and `ServerPlayerDB.java:366`).
The method bodies were not compared instruction by instruction.

## How the Java part works (2.1.2)

1. **Client** (ZombieBuddy loads the jar): `Main.main` (does nothing in a server process) -> `Inject.init`: computes the
   SHA-256 of 6 game classes (`GameServerWorkshopItems`, `PlayerDB`, `PlayerDB$PlayerData`, `ServerPlayerDB`,
   `ServerPlayerDB$NetworkCharacterData`, `CoopMaster`) found via `ClassLoader.getSystemResources` and compares them with
   the `*.sha256` files the build put into the jar (`ServerPlayerDB` also accepts one hard-coded 42.21 hash). Any
   mismatch: the Java part stays off. Then `MethodHandles.privateLookupIn(CoopMaster)`: VarHandles for the private
   fields `serverName`, `adminUsername`, `adminPassword` (read only; it is `final`), `serverTerminationReason`,
   `serverResponded`, `serverProcess`, `serverCommandStream`, `serverThread`, `timeoutWatchThread`; method handles for
   the private `getGarbageCollector`, `readServer`, `watchServer`.
2. **Patch** `CoopMaster.launchServer(String, String, int, boolean)` (`@Patch.OnEnter(skipOn = true)`, `strictMatch`):
   `Inject.launchWithAgent` re-implements the vanilla method and skips it. Compared with the 42.22 bytecode, the command
   is identical (java from `java.home`, `-Xms/-Xmx`, `java.library.path`, `java.class.path`, `user.dir`, `user.home`,
   `-Dzomboid.steam`, GC option, `-Dsoftreset`, `-Ddebug`, `zombie.network.GameServer -coop [-anti-cheats]
   -servername -adminusername -adminpassword <password> -cachedir= ... -debugLogFile=`) **plus
   `-javaagent:<the mod's own jar, real path>`**. Then the same `ProcessBuilder.start`, fields and the game's
   `readServer`/`watchServer` threads as vanilla. The admin password is passed on the command line exactly as vanilla
   does; the full command is kept in `Inject.lastCommand` (memory only, not logged, not exposed to Lua). Falls back to
   vanilla when disabled, not ready, the jar path contains `=`, or `parallel=0` in the settings file.
3. **Child server JVM**: `ServerAgent.premain` (`Premain-Class` in the manifest) repeats the hash gate and registers a
   `ClassFileTransformer` that, for exactly the 8 class names above, on first load only (`classBeingRedefined == null`),
   and only if the class bytes being loaded hash-match the build, returns the bytes of the corresponding
   `shadows/....class.bin` resource from its own jar. Agent argument `no-workshop` skips the Workshop class. Nothing else
   is done with the `Instrumentation` object.
4. **Download loop** (`server/Downloader`, `SteamBackend`, `CoopReporter`, `Settings`): one `SteamWorkshop.DownloadItem`
   at a time with high priority, polls `GetItemState`/`GetItemDownloadInfo`, re-requests or gives up after
   `stallSeconds`, reports the game's own status texts and one `hostunstuck` line (`v=2;done=...;ids=...`) per second via
   `CoopSlave.sendMessage` to the host's client. On a failed item or a timestamp mismatch it calls
   `ZomboidFileSystem.deleteDirectory(<folder from SteamWorkshop.GetItemInstallFolder(id)>)`, as the vanilla loop does
   for a reinstall. The item IDs are the server's own `WorkshopItems`.

Also in the jar: `SelfTest` (a test `main`: reflection, `Class.forName`, `System.exit`, reads its own jar with `JarFile`;
only run by `build.sh`), `LuaApi`.

## Sensitive APIs (predicted scan)

| Where | API | Rule (predicted) | Use |
|---|---|---|---|
| `Inject` | `ProcessBuilder` | hard: process | starts the co-op server, same command as vanilla plus `-javaagent` |
| `ServerAgent` | `java.lang.instrument` | hard: unsafe | `ClassFileTransformer` replacing 8 game classes |
| `shadows/**/*.class.bin` (8) | class files under another name | hard: hidden-class | compiled game classes, not scanned |
| `Inject` | `privateLookupIn`, `VarHandle`, `MethodHandle` on `CoopMaster` | soft: reflection | private fields/methods listed above, constant names |
| `Inject` | string `-adminpassword` | soft: strings | the vanilla command-line flag |
| `HashGate` | `java.net.URL` (`openStream` of `getSystemResources`) | soft: network | reads game class files from the class path (jar: URLs) |
| `Settings` | `java.nio.file.Files` | soft: files | reads `<cache dir>/Lua/HostUnstuck_server.ini` |
| `SteamBackend` | `java.io.File` | soft: files | `exists()` on the item install folder |
| `SelfTest` | `reflect.Method`, `Class.forName`, `System.exit` | soft | test code shipped in the jar |
| `LuaApi` | `@LuaMethod` | soft: lua | `HostUnstuck_java()` (status), `HostUnstuck_javaActive()`, `HostUnstuck_javaEnable(bool)` |
| others | string concatenation / lambdas | soft: reflection | `invokedynamic` only |

Files: `<cache dir>/Lua/HostUnstuck_server.ini` (written by the Lua side with `getFileWriter`, read by `Settings`:
fixed keys, clamped integers); deletion of Steam's install folder for a failing Workshop item (path from Steam, not from
Lua). No network of its own (Steam calls go through the game's `SteamWorkshop`), no native code, no URL or path from Lua.

## Lua

`HU_A_Core.lua` (watchdog state machine), `HU_B_Screen.lua` (wraps `CoopOptionsScreen` message handler, Start/Abort
buttons; `CoopServer:abort()` and the Start button to restart a stuck server; `querySteamWorkshopItemDetails` for item
titles; writes the ini file), `HU_C_Options.lua` (Options > Mods). No `sendClientCommand`/`sendServerCommand`, no
`require`, no URLs, no `loadstring`. Lua can only switch the Java part on/off and read its status.

## Multiplayer

Host side only. The server is the host's own child process; it talks to the host's client through the game's co-op
stdout channel (`CoopSlave`). There are no packets from other players that the mod acts on. Other players are affected
only through the replaced player-save classes: their characters may be saved with buffers up to 64 MB (configurable to
1024 MB) instead of the vanilla cap; the buffer grows in 32 KB steps per overflow (CPU/memory on very large saves).

## Blockers (why no registry entry)

1. **Game classes in the jar.** The jar would contain 8 compiled game classes (two of them from CFR-decompiled game
   source) under `.class.bin` names. CI's game-class check fails on them, they ship game bytecode the scanner
   cannot read (8 hard `hidden-class` findings), and the mod redistributes decompiled The Indie Stone code in the repository,
   in the jar and in the Workshop item (`42/src/zombie`) under the mod's MIT license.
2. **No committed jar**, so not `published`; a `workshop` release would need a build command that reproduces
   `build.sh` (Windows paths, `;` class path, `cygpath`; the hash files come from the builder's `projectzomboid.jar`).
   The jar embeds SHA-256 values of the game classes it was built against (42.22.2 on the author's machine), so CI's
   rebuild only matches the Workshop jar if the dedicated-server jar CI downloads has byte-identical classes.
3. **Hard findings** (process, instrumentation, hidden classes) would each need a trusted reviewer's exception.

What would unblock it: the author drops the bundled game classes (e.g. ZombieBuddy patches applied in the child server,
or transforming only the needed methods of the vanilla bytes), so that only the mod's own code is in the jar and in the
repository.

## Things a reviewer should look at

- Whether the registry wants mods that relaunch the game's server with an extra `-javaagent` at all (powerful mechanism,
  even though it is used narrowly and hash-gated here).
- The README still describes the 2.1.1 architecture ("puts `HostUnstuck.jar` in front of the class path") and says
  "Status: 2.1.1"; the comment in `GameServerWorkshopItems.java` is also outdated. 2.1.2 uses `-javaagent`.
- The deletion path (`ZomboidFileSystem.deleteDirectory` on Steam's install folder): the 42.22 vanilla
  `GameServerWorkshopItems` makes the same call on `GetItemInstallFolder`; confirm that the conditions match too.
- `SelfTest` (with `System.exit`) is shipped in the production jar.

## Result

Nothing malicious found: the process start, the agent and the class replacement are used exactly as described, gated
by hashes of the game classes, and the server command equals vanilla plus `-javaagent`. But it cannot be entered as a
release: its jar bundles compiled (and partly decompiled) game classes, and there is no committed jar or CI-ready build.
