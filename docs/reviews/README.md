# Preliminary reviews

These notes record a first, file-by-file look at mods that were added to the registry as
`status = "pending"` entries. They are **not** signed reviews and do not make anything
`VERIFIED`. A human reviewer reads the source again, compares it with these notes and, if they
agree, signs a review with `bcz review` (see CONTRIBUTING.md).

Entries of the first round are `published` releases (the jars the author committed to the repository at
the given commit), except staircast. `workshop` releases are rebuilt from source by CI, which checks the
Workshop jar against both builds. These upstream mods are not built with the BiteCheck Gradle plugin, so CI does
not rebuild them; instead `bcz source-check` confirms that every class in the jar is declared in
the public source, and the bytecode is compared with the source by hand (`javap -v -p`).

| Mod | Upstream commit | Jars | Hard findings | Notes |
|---|---|---|---|---|
| [zb-hello-world](zb-hello-world.md) | `c5c637d` | 2 | 0 | Draws one line of text on the main menu |
| [z-item-tiers](z-item-tiers.md) | `3958fd7` | 2 | 0 | Item rarity system, needs the `zdk` Lua mod |
| [zb-better-fps](zb-better-fps.md) | `e0159bd` | 7 | 0 | Rendering/CPU optimizations, all off by default |
| [z-mod-unbork](z-mod-unbork.md) | `a9b3405` | 2 | 0 | Compatibility shims for older mods; Lua part needs `zdk` (not reviewed) |
| [zb-macos-hide-menu-bar](zb-macos-hide-menu-bar.md) | `53fab6c` | 2 | 0 | Fixed native calls via LWJGL; also hides the Dock (not in its README) |
| [macos-trackpad-fix](macos-trackpad-fix.md) | `88cb288` | 1 | 0 | Trackpad zoom; reflection on two zoom fields; author calls it an experiment |
| [zb-lua-perf-mon](zb-lua-perf-mon.md) | `f95adf9` | 2 | 0 | Lua performance overlay; its log writer is dead code |
| [z-better-workshop-upload](z-better-workshop-upload.md) | `c7bd197` | 2 | 0 | Filtered Workshop upload; staging copy in the OS temp folder; `-2x` jar from an older commit |
| [real-reset](real-reset.md) | `b024f8f` | 1 | 0 | Server admin chunk reset; paths stay in the save folder, admin only |
| [desync-scope](desync-scope.md) | `68d3bd5` | 1 | 0 | Multiplayer desync diagnostics, only measures; reports in `~/Zomboid/DesyncScope` |
| [staircast](staircast.md) | `0f30357` | 1 | 0 | See the floor above on stairs; `workshop` release: Workshop jar rebuilt from source by CI |
| [zombie-sync-mp](zombie-sync-mp.md) | `bc04220` | 1 | 0 | Smoother zombies in MP; higher send rate, time stamp in the facing angle; own config file only |
| [smooth-ride](smooth-ride.md) | `818b924` | 1 | 0 | Smoother vehicles in MP; higher send rate; config + opt-in CSV trace |
| [stealth-overhaul](stealth-overhaul.md) | `e74d7a6` | 1 | 0 | One patch on `IsoZombie.spotted`; jar byte-identical to a build of the source; no Workshop item found |
| [viewpoint-fps](viewpoint-fps.md) | `22d70bb` | 1 | 0 | FPS governor for Project Viewpoint; GitHub stops at 3.1.0 while the Workshop has 4.1 |
| [viewpoint-source-movement](viewpoint-source-movement.md) | `e271212` | 1 | 0 | `workshop`; Source-style movement; on a server it relaxes speed/no-clip checks for any client |
| [floppy-fabrics](floppy-fabrics.md) | `c4621b9` | 1 | 1 | `workshop`; cloth simulation; hard `unsafe`: retransforms `FBORenderCell` once with ZombieBuddy's Instrumentation |
| [mass-momentum-vehicles](mass-momentum-vehicles.md) | `f3868a4` | 1 | 1 | `workshop`; vehicle mass; hard `native`: patches one constant in PZBullet64.dll (Windows) |
| [mass-momentum-ragdolls](mass-momentum-ragdolls.md) | `f3868a4` | 1 | 0 | `workshop`; ragdolls in MP, same Workshop item as the vehicles mod |

Reviewed but not registrable as they are (no registry entry):

| Mod | Commit | Blocker |
|---|---|---|
| [clear-canopy](clear-canopy.md) | `70e21ed` | v1.0.0 does not compile against 42.22 (`getModIDs()` now returns `List`) |
| [knox-ambience](knox-ambience.md) | `3b6141c` | No Workshop item and no committed jar; hard `unsafe` (Instrumentation, 2 constant call swaps) |
| [download-unstuck](download-unstuck.md) | `6ce3965` | Bundles 8 compiled game classes (decompiled source) as `.class.bin` |
| [pz-optimization-mods](pz-optimization-mods.md) | `fa608c6` | Ships modified game classes copied into the game folder; no build, no Workshop item |

`bcz inspect` also checks the layout: a version folder (`42/`, `42.x/`) next to `common/`, `mod.info`
in one of them, and every jar named in `javaJarFile`. drying-rack-lua-bridge was left out because
it has no version folder.
