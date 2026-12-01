# Shulker Display — result (2026-12-01)

Installed `mods/shulkerdisplay-1.0.0.jar` in the 26.3 instance. Source: `profiles/Fabulously Optimized (2)/shulkerdisplay-mod/` (Gradle/Loom, not git).

## Verified
- `gradle build`: 12 JUnit tests pass (DisplayData round trip/sanitize/keep contents/corrupt data/update tag; RecipeRules display/dye/shulker/named-tag exclusions, clear, rename). Needs `DATA_COMPONENT_INITIALIZERS.build(regs).forEach(PendingComponents::apply)` in test boot (26.x binds item components late).
- `gradle runClientGameTest` (dev client, only this mod + Fabric API): all mixins apply; data-driven recipes load and match (display, clear, rename; vanilla dye still wins for dyes); screenshots confirm lid item on up/side-facing boxes (front face, upright), open-lid follow, GUI flat icon, tooltip/hotbar/screen-title sprite prefix.

## Gotchas found
- 26.3 names: `Items.DYED_SHULKER_BOX.pick(DyeColor)`, `PoseStack.rotate/rotateDegrees`, GUI class `GuiGraphicsExtractor`, hotbar name built in `Hud.extractSelectedItemName` from unstyled `getHoverName`.
- Laid-flat item needs an extra Y 180 so the front face shows.
- Client gametest API 6.0.11: `TestSingleplayerContext.getConnection()` (not `getClientLevel()`).

## Not verified
- Inside the owner's full 280-mod pack (possible overlaps: GUI item mixins from shadowdrop/immersiveui/easegui, Easy Shulker Boxes title when opening from inventory).
