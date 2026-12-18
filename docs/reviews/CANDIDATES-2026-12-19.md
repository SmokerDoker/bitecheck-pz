# Review-Kandidaten KW 51/52 (2026-12-19)

Automatisch gesammelt (Routine "BiteCheck Mod Discovery"). Grober Blick in den Code mit grep auf riskante APIs
(Prozesse, Netzwerk, Dateien, Class-Loading, Unsafe, Reflection). **Keine Review**, nichts davon ist geprüft.
Alle Repos sind öffentlich, enthalten `mod.info` mit `javaJarFile`/`javaPkgName` (ZombieBuddy) und sind noch
nicht in `registry/mods/`.

| Tag | Mod | Repo | Lizenz | Java | Auffälliges (grep) | Release-Typ / Hinweis |
|---|---|---|---|---|---|---|
| Mo | Character Texture VRAM Leak Fix | OX-nd/SmartTextureLeakFix | MIT | 1 Datei, ~60 Zeilen | Unsafe/URLClassLoader nur in `tests/` | `workshop` (ID 3821525282); leichtester Kandidat |
| Di | Controller Aim Assist | wwbwwbwwb233233233/Project-Zomboid-B42-Controller-Aim-Assist | MIT | 5 Dateien, ~820 Zeilen | nichts | Gradle-Build in `java-src/`, keine Tags/Releases |
| Mi | Vanilla Body Shapes (PZK-BF) | PeterHammerman/PZK-BF-VanillaBodyShapes | CC0 | 11 Dateien, ~510 Zeilen | 1x Reflection | `client.jar` eingecheckt (`published`); Inhalt erwachsenenthematisch (Schwangerschaft/Laktation), nur SP |
| Do | Peek a View | armakupub/PeekAView | MIT | 16 Dateien, ~3.600 Zeilen | Reflection (2x `setAccessible`) | 15 Releases (v3.0.0, 2026-09-30), `build.sh`; Wand-Cutaway, Baum-Fade, Treppensicht |
| Fr | Archipelago Mod | thom2305/ProjectZomboidAPMod | MIT | 38 Dateien, ~5.200 Zeilen | WebSocket (Standard `archipelago.gg:38281`, Host vom Spieler eingegeben), Dateischreiben (`Files.write/move/delete`), Reflection | Netzwerk + Dateizugriff: Pfade prüfen; Release-ZIP v0.1.1 |
| Reserve | MyNPCBuddy | Tsarcasm831/-MyNPCBuddy | MIT | 7 Dateien, ~1.700 Zeilen | Reflection | Hello-World-Phase, seit 06/2026 unverändert, `client.jar` eingecheckt; wenig Nutzen |
| Reserve | knoxspeak | luludotdev/knoxspeak | **keine** | 43 Dateien, ~2.300 Zeilen | Loopback-Socket zu TeamSpeak-Plugin | Blocker: keine Lizenz; zusätzlich natives TS3-Plugin (nicht Teil der Java-Review) |
| Reserve (groß) | Living Fellows | thorelvin/living-fellows | MIT | 251 Dateien | nicht geprüft | 5 Releases (v0.27.185, 2026-12-14), Jar eingecheckt; mehr als ein Tag Arbeit |
| Reserve (groß) | Knox Inventory | SVNTHETIK/knox-inventory | NOASSERTION | 76 Dateien | nicht geprüft | Lizenz unklar, 415 MB Repo |

Bewusst nicht aufgenommen:
- `itsloopyo/project-zomboid-headtracking` (MIT): Repo 3,4 GB, über 1.000 Java-Dateien inkl. Stubs, 14 Release-Jars, OpenTrack-Netzwerk. Zu groß für diese Woche.
- `ellyj3rain/sao`, `ellyj3rain/zao` (GPL-3.0): 81 bzw. 35 Dateien, eingecheckte Jars inkl. `SAOAgent.jar` (Java-Agent), keine Releases. Später ansehen.
- `kilroy94/project-viewpoint-vr`, `fopwoc/julia-pz`, `exe-create/KnoxSurvivors`: keine klare Lizenz bzw. sehr groß/experimentell.
- `SeeGeeArtist/Werewolf-Project-Wyldfyre`, `Tsarcasm831`-Reste: 211 Dateien, nur Source-Snapshots.
