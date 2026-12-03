# Shulker Display — result

Installed `mods/shulkerdisplay-1.1.0.jar` (1.0.0 kept as `.disabled`). Source: `profiles/Fabulously Optimized (2)/shulkerdisplay-mod/` (Gradle/Loom, not git).

## 1.1.0 (2026-12-03)
- **Bug (owner report): lid item vanished after one open/close, showed only during the animation.** Cause: BetterBlockEntities (bbe 1.4.0, `optimize.shulker` default on) bakes idle shulkers into the Sodium terrain mesh and only runs the vanilla `ShulkerBoxRenderer` (via its AltRenderDispatcher) while the lid animates. Fix: `BbeCompat` marks displaying boxes `bbe$setSupportedBlockEntity(false)` (reflection, soft dep) from `BlockEntity.loadWithComponents/applyComponents/setComponents` TAIL and re-meshes the section; BBE's mesh builder and render path both read that flag. Other boxes stay optimised.
- **Change: GUI icon shows the lid item seen from above.** `TopView` replaces the GUI 3/4 transform of block-lit models with a +90 X tilt pivoted on the cube centre (`ItemTransform.apply` ends with translate(-0.5) and the local transform runs after it; pivoting on the origin pushed the model out of the atlas slot = blank icon). Result: top face, north up, east right. Flat items unchanged.
- To match, block-lit items now stand upright on the lid (lift 0.125), flat items still lie flat.

## Verified
- 12 JUnit tests pass. Client gametest with the owner's Sodium 0.9.2 + BBE 1.4.0 jars in `dev-mods/` (runtimeOnly): reproduced the vanishing (all idle boxes blank), then fixed; screenshots confirm items after open/close, grass top/chest latch-south/log rings icons, upright blocks.

## Not verified
- Owner's full pack in-game.

## 1.0.0 (2026-12-01)
Lid item, crafting-table display/clear/rename recipes, flat GUI lid icon, sprite name prefix. See git-less history in bot-brain journal.
