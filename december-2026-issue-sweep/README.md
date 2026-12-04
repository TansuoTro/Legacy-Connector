# December 2026 compatibility repair evidence

Evidence for the pull request from `TansuoTro:fix/issue-401-primitive-mobs` to
`kylepitcock/Legacy-Connector:master`. Prepared on 2026-12-05 with Codex assistance.

- Upstream base: `88f45b0c04485d57c6d948a2e5518ff81635581d`.
- Final code branch: `8d48d75199cd4d9fd019f52d16baa93a59d4d820`.
- Earlier repair batch: `7f23e1014`; its server run records `ffcacc0ff`, before
  the log-capture-only harness change.
- Scope: reproduced symptoms associated with #323, #315, #327, #311 and #401.
  These are partial compatibility repairs, not five fully resolved issues.

## Checks

| Check | Revision / scope | Result |
| --- | --- | --- |
| Full gate | Final production code; the last two commits only change the client fixture | PASS: 2273 tests, 0 failures, 0 errors, 12 skipped; 6142 indexed shim classes |
| Primitive Mobs client | `8d48d7519` | PASS: configuration reload, miner profession/skin, original movement AI, native flight paths, real player attacks, clean task/ticking/texture assertions |
| Thermal 1.12.2 server | `852fce3a4`, run `20261205-014417`; final commit changes only the fixture | PASS: unchanged baseline; 60/60 blocks, 147/147 placements, 3 living entity types, 0 failed mods/entity failures/crashes/verifier errors |
| Earlier Thermal 1.12.2 and family 1.4.7 server suites | `ffcacc0ff`, run `20261204-235613` | PASS: unchanged baselines; Thermal 60/60 blocks, 147/147 placements; family 18/18 blocks |
| Earlier client scenarios | Earlier repair batch, not all repeated after #401 | Railcraft recipes, Fossils title, Xycraft crystals/reloads, Thermal modes/tools/Cache, and existing EnderIO item variants passed |

The gate totals include 1019 runtime tests and 1254 loader tests. The twelve
skipped tests belong to the loader module. The server report parser now reads
the complete launch capture so midnight rotation cannot lose early metrics;
no baseline values were changed.

## Primitive Mobs measurements

Exact jars: `primitivemobs-1.2.3a.jar` and `multimob-1.0.5.jar`.

| Behavior | Final observed result |
| --- | --- |
| Multi Mob original configuration callbacks | Saved configuration loads on restart; explicit original reload/postInit succeeds |
| Lost Miner | Profession ID 6, `primitivemobs:miner`, correct lost-miner skin and original held item on server/client |
| Treasure Slime | 3.10 blocks horizontal movement |
| Bewitched Tome | 1.79 blocks horizontal; regression only, since earlier baseline movement was observed |
| Harpy original AI | 6.10 blocks horizontal, 3.89 maximum upward movement |
| Void Eye original AI | 17.31 blocks horizontal, 1.31 maximum upward movement |
| Harpy explicit native flight path | 7.47 blocks horizontal, 6.16 maximum upward movement |
| Void Eye explicit native flight path | 6.72 blocks horizontal, 6.31 maximum upward movement |
| Stone Trollager, stick attack | 0 damage |
| Stone Trollager, iron pickaxe attack | 1 damage |
| Non-stone Trollager, stick attack | 0.208000183 damage |

The movement fixture samples real server ticks and triggers the original wander
goals to remove their random start delay. It does not set movement velocity or
replace the mod's AI. Attack assertions use the native player attack path.

## Images

All images are full-colour JPEGs from the actual game client.

| File | What it shows |
| --- | --- |
| [rock-crusher-gravel.jpg](rock-crusher-gravel.jpg) | Original gravel recipe in JEI with the rare diamond chance preserved |
| [rock-crusher-ordinary.jpg](rock-crusher-ordinary.jpg) | Grouped products from ordinary Rock Crusher operations |
| [fossils-title.jpg](fossils-title.jpg) | Original Fossils 8.0.6 menu using the reconstructed classic title atlas |
| [xycraft-crystals.jpg](xycraft-crystals.jpg) | Original cyan crystal renderer in six orientations |
| [xycraft-crystals-reloaded.jpg](xycraft-crystals-reloaded.jpg) | Crystal colours after resource reload; chunk reload also passed the scenario |
| [thermal-cache-before.jpg](thermal-cache-before.jpg) | Cache face before the GUI item-depth repair |
| [thermal-cache-after.jpg](thermal-cache-after.jpg) | Cache face after the repair |
| [thermal-cache-after-reload.jpg](thermal-cache-after-reload.jpg) | Cache item icon after reopening the world |
| [thermal-drill-area-5.jpg](thermal-drill-area-5.jpg) | Actual drill harvesting, final mode |
| [thermal-saw-area-5.jpg](thermal-saw-area-5.jpg) | Actual saw harvesting, final mode |
| [primitive-lost-miner.jpg](primitive-lost-miner.jpg) | Correct Lost Miner skin in the final Primitive Mobs client scenario |

Other evidence: [gate output](issue401-gate.log),
[final Thermal server metrics](final-thermal1122-result.json),
[earlier two-suite comparison](prior-batch-server-report.txt), and
[earlier family 1.4.7 server metrics](prior-fam147te-result.json).

## Limits

- Graphical verification used `NOPERF=1`; the local performance-mod fixture set
  was unavailable. Sodium/Iris and the rest of that set are not verified.
- Local host: Minecraft 1.21.1, NeoForge 21.1.258, JDK 21. The Primitive Mobs
  reporter's NeoForge 21.1.265 environment has not been reproduced exactly.
- Five Primitive Mobs report symptom groups were reproduced and repaired.
  Bewitched Tome movement is a regression check, not a sixth proven repair.
- Thermal magnet/quiver behavior and the remaining portions of the broad
  compatibility reports are not declared fixed. No reporter confirmation yet.
- Initial entity metadata changes the spawn payload; both sides must use the
  same Connector build.
- The local `bundleJar -PnoMappings125` build passed, but it was not separately
  launched in a user launcher. It omits the 1.2.5 name table and is not a release.
- Original mod jars and Minecraft jars are not included or redistributed.
