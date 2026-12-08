# clear-canopy (preliminary review)

- Source: https://github.com/armakupub/ClearCanopy, tag `v1.0.0` = commit `70e21edd7183b729c48fad4e3c79d9771872cf19` (2026-08-01).
  The only later commit, `67fc5f3` (HEAD, same day), changes `.gitignore`, `README.md`, `workshop.txt` and
  `workshop_description.txt` only (adds the Workshop ID); no Java or build change.
- License: MIT. Author: armakupub. Requires ZombieBuddy (annotations in `me.zed_0xff.zombie_buddy`, i.e. ZombieBuddy 2.x) and Build 42.20+.
- Workshop item: 3775287604 (`workshop.txt` at HEAD, README).
- Proposed release type: `workshop` — **no registry entry created**, see "Blocker" below.
- Reviewed: 2026-12-08, every file of the repository at the tag: 2 Java files (153 lines), `build.sh`,
  `build.local.example`, both `mod.info` files, `.gitignore`, `gen_poster.py` (Pillow script that draws the
  poster, not part of the mod), `workshop.txt`, README, LICENSE, images.

## Jars

No jar is committed, and the GitHub release `v1.0.0` has no assets. The Workshop jar
(`mods/ClearCanopy/42.20/media/java/client/clearcanopy.jar`) was **not** available here (item not
downloaded), so it was not scanned or compared.

To get scanner numbers, the source was compiled locally (javac 25.0.5, `--release 17`, `-proc:none`,
against the 42.22 game jar and ZombieBuddy 2.3.4) after changing one declaration (see Blocker) — this is
not the jar players load:

| Jar | Classes | Scan | Note |
|---|---|---|---|
| local test build (not distributed) | 3 | 0 hard, 1 soft | plus `LICENSE` and `META-INF/LICENSE`, as `build.sh` adds them |

The soft finding ("method handles" in `ClearCanopyMod`) is the `invokedynamic` string concatenation in
`trace()` (`"[ClearCanopy] " + msg`). No reflective access.

## Build

`build.sh` (not run): sources `build.local` if present (per-machine paths, gitignored), checks that
`ProjectZomboid64.exe` is not running (`tasklist`), compiles `src/**/*.java` with a local Windows JDK
(`javac.exe --release 17 -classpath projectzomboid.jar;ZombieBuddy.jar`), copies `LICENSE` to the jar
root and to `META-INF/`, packs with `jar --create`, then stages the mod folder
`ClearCanopy/{mod.info, poster.png, icon.png, 42.20/{mod.info, poster.png, icon.png, media/java/client/clearcanopy.jar}}`,
deletes and re-copies it to `$USERPROFILE/Zomboid/mods/ClearCanopy`, and optionally to the Workshop
staging tree (`WORKSHOP_STAGE_MOD`, example `Zomboid/Workshop/ClearCanopy/Contents/mods/ClearCanopy`).
No downloads, no dependency manager. The `rm -rf` targets are the build dir and the two install paths.

From this layout the Workshop jar path is `mods/ClearCanopy/42.20/media/java/client/clearcanopy.jar`
(inferred, not checked against the item).

`mod.info` (both): `id=ClearCanopy`, `require=ZombieBuddy` (`\ZombieBuddy` in `42.20/`),
`javaJarFile=media/java/client/clearcanopy.jar`, `javaPkgName=pzmod.clearcanopy`, `modversion=1.0.0`.

## What the code does

| Class | Purpose |
|---|---|
| `Patch_IsoTree$Patch_render` | ZombieBuddy `@Patch` on `zombie.iso.objects.IsoTree.render`, `@Patch.OnEnter(skipOn = true)`: returns `true` (skip the render) when the mod is active, the camera player's square is in a room, the tree sprite name contains `JUMBO`, and the sprite's screen box (sizes from `FBORenderChunk.JUMBO_*_WIDTH/HEIGHT`, `FLOOR_HEIGHT`) plus one tile (`FLOOR_WIDTH`) covers the player's screen position. Any exception → `false` (game renders normally). |
| `ClearCanopyMod` | Helpers. `isActiveForCurrentFrame()` caches per frame/player index whether `ClearCanopy` is in `ZomboidFileSystem.instance.getModIDs()` (works around advice staying in the JVM after the mod is disabled); errors count as active. `isCameraPlayerIndoor()` reads `IsoCamera.frameState.camCharacterSquare.isInARoom()`. `trace()` prints to `System.out`. |

ZombieBuddy weaves by method name, so the advice also lands on the private `render` overload; the
comment says the outer skip makes the inner one a no-op.

Bytecode references outside the game and ZombieBuddy: `java.util.ArrayList`, `String`, `System.out`,
string concatenation. The only `zombie.*` class from the step-3 list is `ZomboidFileSystem`, used for
`getModIDs()` (read the active mod list) only — no paths, no file access.

**Not present:** files, network, processes, native code, class loading, reflection, threads, Lua-callable
code (`@LuaMethod`, `Exposer`), multiplayer code, obfuscation. Client-side rendering only; nothing is
saved ("nothing is left in your save" holds).

## Blocker: the source does not compile against the current game

`ClearCanopyMod.isModActive()` declares `ArrayList<String> modIds = ZomboidFileSystem.instance.getModIDs();`.
In the current public game (42.22, local `projectzomboid.jar`, `Core.gameVersion = 42.22`)
`getModIDs()` returns `java.util.List<String>`, so javac fails with "incompatible types: List<String>
cannot be converted to ArrayList<String>". CI builds `workshop` releases against the current public
branch of the dedicated server, so the build command fails there and CI cannot rebuild the Workshop jar.
With `java.util.List` instead of `ArrayList` it compiles (that is the local test build above), but a
changed source would not give the Workshop jar's bytes.

An entry would only work with `[build] game_branch` set to a Steam branch of app 380870 that still serves
42.20/42.21 (not checked whether one exists), or after the author fixes the source and re-uploads.
The entry it would get (draft, not created):

```toml
mod = "clear-canopy"
version = "1.0.0"
commit = "70e21edd7183b729c48fad4e3c79d9771872cf19"

[build]
type = "workshop"
workshop_id = "3775287604"
jdk = "temurin-25"
command = "mkdir -p build/classes/META-INF && javac --release 17 -classpath \"$PZ_GAME_DIR/java/projectzomboid.jar:$ZOMBIEBUDDY_JAR\" -d build/classes $(find src -name '*.java') && cp LICENSE build/classes/LICENSE && cp LICENSE build/classes/META-INF/LICENSE && jar --create --file build/clearcanopy.jar -C build/classes ."
artifacts = ["build/clearcanopy.jar"]
workshop_artifacts = ["mods/ClearCanopy/42.20/media/java/client/clearcanopy.jar"]
```

The author used a Zulu JDK 25 (`build.local.example`); whether Temurin 25's javac gives the same class
bytes is not verified.

## Correctness (not security)

- **Already broken on 42.22 at run time, silently.** The Workshop jar was compiled against
  `()Ljava/util/ArrayList;`. On 42.22 that call throws `NoSuchMethodError`, which `isModActive()` catches
  (`catch (Throwable)`) and treats as "active". Effect: the tree hiding still works, but the
  "is ClearCanopy still in the mod list" self-check is always true, so after disabling the mod in the
  same game session the patch keeps hiding trees until restart. The `NoSuchMethodError` is thrown and
  caught once per frame (cached per frame), a small cost.
- Hides whole jumbo trees, not only the crown; visual only.

## Things a reviewer should look at

- Whether a `game_branch` with 42.20/42.21 exists on the dedicated server (app 380870); otherwise ask the
  author for a release that compiles on 42.22 (`List<String>`), then submit that.
- Download Workshop item 3775287604 and confirm the jar path and that it has exactly the 3 classes plus
  the two `LICENSE` files (`bcz scan`, `javap -v -p`).
- Report the `getModIDs()` type change upstream.

## Result

Nothing suspicious: a small, readable render patch with no sensitive APIs. Blocked only by the build:
the v1.0.0 source does not compile against the current game, so CI cannot rebuild and compare the
Workshop jar. No registry entry was created.
