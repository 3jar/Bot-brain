# Shulker Display — design spec (2026-12-01)

Client+server Fabric mod for the owner's singleplayer 26.3 instance (`profiles/Fabulously Optimized (2)`). Mod id `shulkerdisplay`, package `com.jar3.shulkerdisplay`, source in `profiles/Fabulously Optimized (2)/shulkerdisplay-mod/`, built with Loom like `smallhands-mod` (MC 26.3 unobfuscated, loader 0.20.1, Java 25 toolchain, release 21). Runtime dependency: Fabric API (already installed) for mod data/resource loading only.

## Features

1. **Display recipe (crafting table, shapeless):** 1 shulker box (any color) + 1 other item X -> the same shulker box (contents, name, color kept) that displays X on its lid. X is consumed (normal crafting consumption; vanilla crafting remainders such as empty buckets still return). Recombining replaces an existing display.
   - Excluded as X: shulker boxes, dyes (keeps the vanilla shulker dyeing recipe working), name tags that carry a custom name (those trigger feature 2).
   - Stored X is `X.copyWithCount(1)` with `minecraft:container` and `minecraft:bundle_contents` removed, so the label never holds a nested inventory.
2. **Clear recipe:** a displaying shulker box alone in the grid -> the same box without a display.
3. **Rename recipe:** 1 shulker box + 1 name tag with a custom name -> box with `minecraft:custom_name` = the tag's name. Name tag is consumed. Display is kept.
4. **Placed block:** the display item is drawn flat on the lid's outer face like an invisible item frame, scale 0.5, moving with the lid while it opens. Up-facing box: item top points north. Side/down-facing box: item stays upright relative to the face. Uses the block light at the box.
5. **GUI icon:** in any GUI slot (inventory, hotbar, containers), a displaying box is drawn as a flat top-down view: lid top texture (region u16-32, v0-16 of `textures/entity/shulker/shulker[_<color>].png`, 64x64 logical) filling 16x16, with X drawn centered at 75% (12px). Count/durability decorations unchanged. Other contexts (hand, dropped, item frame) keep the vanilla 3D box.
6. **Name emoji:** wherever the styled item name is shown (tooltip first line, hotbar selected-item name), a displaying box's name is prefixed with `[2px space][X sprite][2px space]`. The sprite is a vanilla `object`/`atlas` text component (`AtlasSprite(atlas, sprite)`) resolved client-side from X's model particle sprite; if unresolvable, no prefix. The container title shown when opening a placed displaying box gets the same prefix. Anvil rename text (unstyled `getHoverName`) is untouched.

## Data model

- Display item lives in vanilla `minecraft:custom_data` under key `shulkerdisplay:item`, encoded with `ItemStack.CODEC` through registry ops. No custom registered data component, so removing the mod never invalidates items: boxes and contents stay intact, only the visuals and recipes disappear.
- Item -> block -> item persistence relies on vanilla `BlockEntity` component carry-over (unconsumed components are stored on the block entity and re-attached on break).
- Client sync: mixin into `ShulkerBoxBlockEntity` adds `getUpdatePacket()` (`ClientboundBlockEntityDataPacket.create`) and a `getUpdateTag` carrying only the `components` entry with `custom_data`. Box inventory is not sent to the client.

## Components (units)

| Unit | Side | Job |
|---|---|---|
| `DisplayData` | common | read/write/clear the display item on a stack or a component map; decode cache |
| `ShulkerDisplayRecipe`, `ShulkerClearRecipe`, `ShulkerRenameRecipe` + serializers | common | the three `CustomRecipe`s, registered in `RECIPE_SERIALIZER`; JSON files in `data/shulkerdisplay/recipe/` |
| `ShulkerBoxBlockEntityMixin` | common | update packet/tag |
| `ShulkerBoxRendererMixin` (+ render-state field) | client | extract `ItemStackRenderState` for X (FIXED context) and submit it on the lid |
| `GuiItemMixin` on `GuiGraphicsExtractor.item(...)` | client | flat lid + 75% item, re-entrancy guard |
| `NamePrefix` + `ItemStackNameMixin` (`getStyledHoverName`) + `ShulkerBoxScreenMixin` (title arg) | client hook on common class | emoji prefix; hook is null on a dedicated server |
| `assets/shulkerdisplay/font/margin.json` | client | `space` provider, 2px advance |

## Error handling

- Corrupt or undecodable `shulkerdisplay:item` -> treated as no display (log once at debug).
- Sprite lookup failure or missing-texture sprite -> no emoji prefix.
- Render paths never throw into vanilla code; failures skip the overlay.

## Testing

- Build: `gradle build` in `shulkerdisplay-mod/`, jar copied to `mods/`.
- No automated game tests. Owner checklist in-game: each recipe (incl. dye still dyes, filled box keeps contents), place/break round trip, reload world, open/close animation, side-facing box, GUI icon in inventory/hotbar/chest, tooltip + hotbar name prefix, container title prefix, remove mod -> boxes intact.

## Out of scope

Recipe-book entries, Jade tooltip changes, displaying on held/dropped 3D boxes, multiplayer server use.
