[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [ink](../index.md) / InventoryHandlerOptions

# Interface: InventoryHandlerOptions

Defined in: [src/ink/inventoryHandler.ts:16](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L16)

Options of [createInventoryHandler](../functions/createInventoryHandler.md).

## Properties

### characterIds?

> `optional` **characterIds?**: readonly `string`[]

Defined in: [src/ink/inventoryHandler.ts:29](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L29)

Known character IDs (e.g. `characterIds` from Pixi'VN's generated file).

***

### customerId?

> `optional` **customerId?**: `string`

Defined in: [src/ink/inventoryHandler.ts:23](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L23)

The owner who buys and sells when `# buy` / `# sell` have no `customer`, usually the
player's character id.

***

### itemIds?

> `optional` **itemIds?**: readonly `string`[]

Defined in: [src/ink/inventoryHandler.ts:25](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L25)

Known item IDs (e.g. `inventoryItemIds` from the generated file) for runtime validation.

***

### onFailure?

> `optional` **onFailure?**: (`result`, `command`) => `void`

Defined in: [src/ink/inventoryHandler.ts:34](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L34)

Called when a command fails validation (unknown id, not enough money, ...). By default the
failure is logged with `console.warn`; the story always continues.

#### Parameters

##### result

[`InventoryResult`](../../index/type-aliases/InventoryResult.md) & `object`

##### command

`string`[]

#### Returns

`void`

***

### sections?

> `optional` **sections?**: `Partial`\<`Record`\<`Section`, `boolean`\>\>

Defined in: [src/ink/inventoryHandler.ts:18](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L18)

Omit to enable every section; otherwise only sections set to `true` are registered.

***

### shopIds?

> `optional` **shopIds?**: readonly `string`[]

Defined in: [src/ink/inventoryHandler.ts:27](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L27)

Known shop IDs (e.g. `inventoryShopIds` from the generated file).
