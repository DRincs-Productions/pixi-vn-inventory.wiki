[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / testing

# Variable: testing

> `const` **testing**: `object`

Defined in: [src/testing.ts:277](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/testing.ts#L277)

Opt-in testing bridge for AI agents and browser scripts: inspect inventories, definitions and
shops, and drive inventory and shop operations, through `window.inventory`. It works together
with Pixi'VN's `window.pixiVN` bridge (`Game.testing`), which drives narration and saves.

## Type Declaration

### disable

> **disable**: () => `void`

Detach the API from `window` and stop recording events.

#### Returns

`void`

### enable

> **enable**: (`options?`) => [`InventoryTestingAPI`](../interfaces/InventoryTestingAPI.md)

Create the testing API and attach it to `window[windowKey]` (default `"inventory"`).
`vitePluginInventory` does it automatically while its dev server runs. Never enable it in
production builds.

#### Parameters

##### options?

###### windowKey?

`string`

#### Returns

[`InventoryTestingAPI`](../interfaces/InventoryTestingAPI.md)

### isEnabled

> **isEnabled**: () => `boolean`

Whether the testing API is enabled.

#### Returns

`boolean`
