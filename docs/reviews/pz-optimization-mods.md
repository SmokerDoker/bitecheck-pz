# pz-optimization-mods (preliminary review)

- Source: https://github.com/galaxy321/pz-optimization-mods, commit `fa608c67330dc707c5606cdec31059732099cdec`
  (2026-10-20, HEAD of `main`, no tags, no GitHub releases).
- License: The Unlicense (public domain). Author: galaxy321.
- Workshop: none. The README says "None of them is on the Steam Workshop, so you install them by hand."
- Proposed release type: none — **no registry entry created**, see "Blockers".
- Reviewed: 2026-12-08. All Java in the repository (`load-fix/`, 20 files, 1876 lines, including tests,
  stubs and the `bake/` tool), the two PowerShell scripts in `load-fix/builtin/`, `baked.properties`,
  all `mod.info` files, the READMEs. The committed `.class` files in `load-fix/builtin/game/` were scanned
  (see below) but not compared with the source class by class. Lua mods (Chunk Load Sieve, UI Throttle,
  Hitch Fix, LGEP Chunk Load Patch, Lua Event Profiler 1/2, Crane) are out of scope (no Java) and were
  not read.

## What is in the repository

Eight separate mods, one folder each. Only **Load Fix** (`load-fix/`) contains Java. The others are
Lua-only and have no jar.

Load Fix exists in two forms, both documented in `load-fix/README.md`:

1. **ZombieBuddy mod (0.1.x–0.5.2)**: `src/pzmod/loadfix/*.java` with `@Patch` classes, meant to be
   built into `LoadFix/42/media/java/loadfix.jar`. That jar is **not committed**, and there is no build
   file (the README describes the javac call; `test/run.sh` builds against stubs).
2. **"Built into the game" (0.6.0, the current version)**: `bake/` runs ByteBuddy over
   `projectzomboid.jar` and writes modified copies of 4 game classes (`zombie/Lua/LuaManager`,
   `zombie/ZomboidFileSystem`, `ZomboidFileSystem$PZFolder`, `zombie/gameStates/ChooseGameInfo`) with the
   patches built in. These copies and Load Fix's own classes are **committed** in
   `load-fix/builtin/game/` (12 `.class` files + `baked.properties`). `install-loadfix-builtin.ps1`
   copies them into the game folder, which is ahead of `projectzomboid.jar` on the classpath ("the pzopt
   way"). The committed `LoadFix/42/mod.info` is a code-free marker (no `javaJarFile`): ticking the mod
   does nothing.

## Blockers

- **Not distributed as a ZombieBuddy jar.** Players of 0.6.0 run modified game classes from the game
  folder, which BiteCheck/ZombieBuddy never loads or checks; there is no jar to verify.
- **Game classes in the repository.** `builtin/game/zombie/*.class` are patched copies of the game's own
  classes (class version 69). CI refuses any jar containing game classes, and redistributing them is a
  licensing problem for the game's code.
- **No Workshop item and no committed jar** for the ZombieBuddy variant, so neither `workshop` nor
  `published` applies. No build file either; a `rebuild` would need a new build script from the author.
- `builtin/install-loadfix-builtin.ps1` reads `loadfix-installed.txt`, which is not committed, so the
  installer cannot run from this repository as is.

## What the code does (Load Fix)

Speeds up the game's folder walks at boot, on Lua reload and on save load. Each patch stands in for a
game method and gives the same results with fewer file-system calls; on any error it returns `false`
and the game's own method runs.

| Class | Purpose |
|---|---|
| `Main` | Prints which parts are on (`System.getProperty("loadfix.*")` switches). |
| `Patches` | 8 `@Patch` advices: `LuaManager.searchFolders`, `LuaManager.LoadDirBase` (report), `ZomboidFileSystem.searchFolders`, `.walkGameAndModFilesInternal`, `.getRelativeFile(URI,String)`, `.init`, `ZomboidFileSystem$PZFolder.set`, `ChooseGameInfo.Reset`; the logic they forward to; `bakedStart()`/`bakedMismatch()` for the 0.6.0 form. |
| `FastWalk` | Re-implementations of the three walks with `File.list()` and `Files.walkFileTree` (read-only listing), plus `relativeFile` (`URI.relativize`). |
| `KnownFile` | `File` subclass that caches `isDirectory()`/`isFile()` from the listing. |
| `ZfsInit` | `ZomboidFileSystem.init()` rewritten from the bytecode, one step changed (folder-or-not answer from the listing). |
| `Original`, `Verify` | The game's methods for comparison, and a stand-alone check tool (`main`). Not called by the patches. |
| `bake/Baker`, `bake/Advices` | Build-time tool: ByteBuddy `redefine` of the 4 game classes, writes them and `baked.properties` to an output dir. |

### Sensitive APIs

- **`java.net.URI` / `java.net.URL`: no network.** `URI` is the parameter type of the patched game
  methods (`searchFolders(URI, File)`, `getRelativeFile(URI, String)`) and is used for
  `File.toURI()` / `URI.relativize` path arithmetic. `URL` appears only in `Patches.bakedMismatch()`:
  `ClassLoader.getResources("zombie/ZomboidFileSystem.class")` returns `jar:` URLs; the one whose path
  contains `projectzomboid.jar!` is turned into a file path, opened read-only with `JarFile`, and the four
  class entries are hashed (SHA-256) and compared with `baked.properties`. No `openConnection`, no
  sockets, no HTTP. The scanner's `network` finding ("opens URLs") on `Patches` is this.
- **Files:** read-only listing and `isDirectory`/`getCanonicalFile` of the folders the game itself passes
  in (game `media`, mod folders, Workshop folders). Nothing is written or deleted by the mod code.
  Only `bake/Baker` writes (`Files.write` of the baked classes into the output dir given on its command
  line) — a developer tool, not loaded in game.
- **Reflection:** constant names only — private fields `ZomboidFileSystem.loadList`, `localWorkdir`,
  `workdir`, `anims`, `animsX`, `animSets`, `actiongroups`, `allAbsolutePaths`, and the static
  `ChooseGameInfo.Mods` (`Class.forName("zombie.gameStates.ChooseGameInfo")`), plus public fields of the
  mod objects (`baseFile` … `common`/`version`). `ZfsInit` writes `localWorkdir` like the game's `init`.
- **System properties:** `loadfix.*` switches only.
- **PowerShell scripts** (`builtin/*.ps1`, run by the user, not by the game): copy/delete files listed
  with hashes in `loadfix-installed.txt` inside the game folder, and move `Zomboid/mods/LoadFix` to
  `Zomboid/mods-disabled`. Hash checks before overwrite/delete; refuses if `projectzomboid.jar` has a
  different hash. Default game path is the Steam path on `C:`.

No processes, native code, class loading (other than the 0.6.0 classpath trick itself), threads,
Lua-callable code or obfuscation in the Load Fix sources.

### Scan of the committed `builtin/game/` classes (packed into a jar locally)

12 classes, 0 hard, 22 soft. The Load Fix classes give `files` (File/Files listing), `reflection`
(the fields above; method handles = lambdas/string concatenation) and `network` (`URL` in
`bakedMismatch`, as above). The other findings are on the four game classes themselves (e.g.
`zombie.Lua.LuaManager`: `lua`, `lua-access`), i.e. the game's own code. The committed classes were
baked for an older game: `baked.properties` lists `ZomboidFileSystem` as `c4e5a512…`, the 42.22 jar's
class is `9f902cc9…`. `pzmod/loadfix/*.class` are Java 21 (version 65), the README says `--release 21`.

## Correctness (not security)

- 0.6.0 replaces game classes on disk. After a Steam update the old copies still shadow the new game
  classes; the author documents this ("run the uninstaller before a game update") and `bakedStart()`
  only turns the patches off, it cannot undo the shadowing. With the current game (42.22) the committed
  copies no longer match.
- The re-implemented walks must return exactly what the game returns; the author tests this with stubs
  and on one PC. `ZfsInit` duplicates the game's `init`, so any game change there is silently overridden.

## Things a reviewer should look at

- Decide whether a mod that patches the game folder (outside ZombieBuddy) can be in the registry at all.
  If the author wants an entry: a ZombieBuddy jar (the 0.5.2 form) with a build file, on the Workshop or
  committed, and no game classes in the repository.
- The Lua mods are outside BiteCheck's scope; Hitch Fix/Chunk Load Sieve patch other mods' Lua handlers.

## Result

Nothing malicious found: `java.net` is used only for path URIs and to find and hash the game jar
on the classpath; file access is read-only listing of game/mod folders. Not registrable as it stands:
no jar for players, the current Load Fix ships modified game classes into the game folder, and there is
no Workshop item or build file. No registry entry was created.
