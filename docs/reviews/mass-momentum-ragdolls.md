# mass-momentum-ragdolls (preliminary review)

- Source: https://github.com/devatiywork/mass-and-momentum, tag `v1.0.5` = commit `f3868a456c9c0f7bba4f60e4d715481833b2c45c` (2026-10-13)
- License: MIT. Author: devatiywork (`mod.info`: "Jaime Lannister"). Mod id `LabRagdollMP`, `modversion=1.0.5`,
  `versionMin=42.21`, `require=\ZombieBuddy`, `ZBVersionMin=2.3.2`. No Lua, no media besides `mod.info` and a poster.
- The optional second mod of the Workshop item 3810710740 ("Mass & Momentum: Multiplayer Ragdolls"); the main mod
  is [mass-momentum-vehicles](mass-momentum-vehicles.md). Same repository, same tag, same `build.sh`.
- Release type: workshop (jar from Workshop item 3810710740, rebuilt from source by CI). No jar is committed.
- Reviewed: 2026-12-08, all 10 Java files of `mods/LabRagdollMP/src` completely (870 lines), `build.sh`,
  `CHECKSUMS.md`, `mod.info`, README.

## Jars

| Path (Workshop item) | SHA-256 | Classes | Scan | Source check |
|---|---|---|---|---|
| `mods/LabRagdollMP/42/media/java/LabRagdollMP.jar` | `41d1ed78b98eee0fd1e163cce07a48cc48b26769b507cf6acf6fcc2f3fc58052` (from `CHECKSUMS.md`, reproduced locally) | 12 | 0 hard, 8 soft | all classes in source |

Building by hand as `build.sh` does (javac `--release 17` from Microsoft OpenJDK 17.0.19, and again with 17.0.21;
`DevBuild.class` removed; `jar --no-compress --date=…` with the fixed manifest) gives exactly the hash that
`CHECKSUMS.md` lists for 1.0.5 (unchanged since 1.0.4; 1.0.3 was `0a7653f5…`). The Workshop jar itself was not
downloaded here; CI's `jar-compare` checks it. Build details and the release command: see
[mass-momentum-vehicles](mass-momentum-vehicles.md#build). This jar does not need JDK 25, but `build.sh` always
builds both mods, so the release uses the same command.

## What the code does

Lifts three multiplayer-only locks so zombies ragdoll in multiplayer as in singleplayer. Each patch is an
`@Patch.OnExit` that, only when vanilla returned `false` and the safety gate is open, re-evaluates the vanilla
conditions without the `GameClient.client || GameServer.server` branch:

| Class | Patch | What it re-checks |
|---|---|---|
| `Patch_IsoGameCharacter_canRagdoll` | `IsoGameCharacter.canRagdoll` | debug `DisableRagdolls` flag, `usePhysicsHitReaction` option, `maxActiveRagdolls` limit, `wornClothingCanRagdoll`, `canCurrentStateRagdoll` |
| `Patch_Core_usePhysicsHitReaction` | `Core.getOptionUsePhysicsHitReaction` | returns the real option value (private field `optionUsePhysicsHitReaction`, read via reflection) |
| `Patch_corpsePose` | `IsoGameCharacter.canUseCurrentPoseForCorpse` | scene culled, active model, animation player, ragdoll active or first frame done; plus: a ragdoll must be measured and not upright |
| `LabGate` | | same as in the vehicle mod: `LabRagdollMP` in `ZomboidFileSystem.getModIDs()` or `ActiveMods` `loaded`/`currentGame`; fail-open |
| `CoopServerAgent`, `Patch_coopServerName`, `Patch_coopServerAgent` | `CoopMaster.launchServer`, `getGarbageCollector` | identical to the vehicle mod's classes (only the package and mod id differ): adds the game's ZombieBuddy agent to the hosted co-op server through `@<tmpdir>/mass-momentum-coop-server.args` when `LabRagdollMP` is in that server's `Mods=`; if the other mod already wrote it, nothing is changed |
| `Main`, `Log`, `DevBuild` | | logging; preloads `CoopMaster`, `IsoGameCharacter`, `Core` (constant names); `DevBuild` is not in the Workshop jar |

Errors disable the respective patch (`broken`) and fall back to vanilla.

## Sensitive APIs

- **Files (soft, `CoopServerAgent`)**: writes `<java.io.tmpdir>/mass-momentum-coop-server.args`, reads
  `<cachedir>/Server/<name>.ini`. Same code and same concerns as described in
  [mass-momentum-vehicles](mass-momentum-vehicles.md#co-op-server-the-mod-changes-how-the-game-starts-the-hosted-server):
  the hosted server gets ZombieBuddy with `policy=deny-new` (it then loads all Java mods the player approved with
  "remember"); with BiteCheck's launcher (`-agentlib:jsNative`) nothing is added; fixed file name in a shared
  `/tmp` on multi-user Linux.
- **Reflection (soft)**: constant names only: `Core.getInstance`, `getOptionUsePhysicsHitReaction`,
  `getMaxActiveRagdolls`, `RagdollController.getNumberOfActiveSimulations`, field `wornClothingCanRagdoll`
  (searched up the class hierarchy), private field `Core.optionUsePhysicsHitReaction` (`setAccessible`, read
  only), `canCurrentStateRagdoll`, pose methods; `zombie.ZomboidFileSystem`/`ActiveMods` in `LabGate`.
  "Method handles" are string concatenation only. `Class.forName` in `Main`/`Log` checks for constant class names.
- `ManagementFactory.getRuntimeMXBean().getInputArguments()` (co-op agent), `System.getProperty("java.io.tmpdir")`.
- Not present: native code, network, processes, class loading, Lua exposure, obfuscation.

## Network and multiplayer

No packets and no client commands. The patches change only local decisions (may this character ragdoll, may the
corpse keep its pose) on whichever process runs them. Nothing a client sends is acted on.

## Lua-callable surface

None (no `@Exposer`, no Lua files).

## Things a reviewer should look at

- The co-op server agent (see the vehicle review): same decision applies here.
- `LabGate` is fail-open; ragdolls are visual, so this only matters for consistency with other players.
- Ragdolls in multiplayer are more physics load on clients; the vanilla `maxActiveRagdolls` limit still applies.

## Result

Nothing suspicious. A small mod: three return-value patches that remove the multiplayer branch of vanilla checks,
plus the shared co-op server agent. Reproducible to the hash in `CHECKSUMS.md`; no hard findings.
