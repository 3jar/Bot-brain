# Shulker Display Implementation Plan

> Execution: inline in the owner's session (no subagents unless the owner asks). Spec: work/shulker-display/SPEC.md. Deviation from writing-plans template: code lives in the repo files, not duplicated here; each task lists files, verified 26.3 API facts, and the check that proves it.

**Goal:** Fabric 26.3 mod `shulkerdisplay` per SPEC.md.
**Architecture:** display item in vanilla `custom_data` (`shulkerdisplay:item`); 3 `CustomRecipe`s; common BE sync mixin; client mixins for block render, GUI icon, name prefix, screen title.
**Tech stack:** Loom (`net.fabricmc.fabric-loom` 1.18.2, unobfuscated 26.3), Fabric Loader 0.20.1, Fabric API 0.165.0+26.3 (resource loading + client gametest), JUnit 5 via fabric-loader-junit, Gradle 9.7.1 (`/opt/homebrew/bin/gradle`), JDK 25 (`/opt/homebrew/opt/openjdk@25`).
**Project dir:** `profiles/Fabulously Optimized (2)/shulkerdisplay-mod/` (not git; no commits).

## Verified 26.3 API facts
- `CustomRecipe()` no-arg; abstract `matches(CraftingInput, Level)`, `assemble(CraftingInput)` (no registries arg), `getSerializer()`; `RecipeSerializer` is a record `(MapCodec<T>, StreamCodec<RegistryFriendlyByteBuf,T>)`.
- Shulker dyeing is `minecraft:crafting_transmute` with `#minecraft:shulker_boxes` + specific dye -> exclude stacks having `DataComponents.DYE`.
- `BlockEntity.loadWithComponents` reads `components` via `DataComponentMap.CODEC`; default `getUpdateTag` is empty; `ShulkerBoxBlockEntity` overrides neither `getUpdatePacket` nor `getUpdateTag`.
- `ShulkerBoxRenderer.extractRenderState(ShulkerBoxBlockEntity, ShulkerBoxRenderState, float, Vec3, CrumblingOverlay)` / `submit(ShulkerBoxRenderState, PoseStack, SubmitNodeCollector, CameraRenderState)`; state has `direction`, `color`, `progress`, `lightCoords`. Lid: `setPos(0, 24 - progress*8, 0)`, `yRot = 270deg*progress`.
- `ItemModelResolver.updateForTopItem(state, stack, ctx, level, ItemOwner, seed)`; `ItemStackRenderState.submit(pose, collector, light, overlay, outline)`, `pickParticleMaterial(RandomSource) -> Material.Baked(sprite)`.
- GUI: `GuiGraphicsExtractor` private `item(LivingEntity, Level, ItemStack, int, int, int)`; `blit(RenderPipeline, Identifier, x, y, u, v, w, h, texW, texH)`; `pose()` is `Matrix3x2fStack`.
- Text: `Component.object(new AtlasSprite(atlasId, spriteId))`; atlas ids `minecraft:blocks|items` (sprite.atlasLocation() is `textures/atlas/<id>.png`); `Style.withFont(new FontDescription.Resource(id))`.
- Lid top = texture region u16..32 v0..16 of 64x64 `textures/entity/shulker/shulker[_color].png` (checked visually).

## Tasks
1. **Scaffold** build.gradle/settings/properties/fabric.mod.json/mixin configs. Check: `gradle build` succeeds with empty initializer.
2. **DisplayData + RecipeRules (TDD)**: tests first (`DisplayDataTest`, `RecipeRulesTest`) for round trip, sanitize, keep contents, rules incl. dye/shulker/named-tag exclusions, clear and rename. Check: tests fail, then pass.
3. **Recipes**: 3 `CustomRecipe` classes + serializers registered in `ShulkerDisplay.onInitialize`; JSON in `data/shulkerdisplay/recipe/`. Registry access for `assemble` captured in `matches(level)`. Check: tests for assemble results pass.
4. **BE sync mixin**: `getUpdatePacket`/`getUpdateTag` (only `components.custom_data`). Check: unit test on tag builder.
5. **Block render mixin** (state holder + extract + submit on lid). Check: client gametest screenshot of up- and south-facing boxes.
6. **GUI icon mixin**. Check: gametest screenshot of inventory with a displaying box.
7. **Name prefix + title**: `ItemStackNameMixin` (render thread only), `ShulkerBoxScreenMixin` via `Screen.title` accessor, `font/margin.json`. Check: gametest screenshot of tooltip.
8. **Install**: copy jar to `mods/`, log result, owner in-game checklist from SPEC.md.
