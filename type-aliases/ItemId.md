[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / ItemId

# Type Alias: ItemId

> **ItemId** = \[keyof [`InventoryItemIds`](../interfaces/InventoryItemIds.md)\] *extends* \[`never`\] ? `string` : keyof [`InventoryItemIds`](../interfaces/InventoryItemIds.md)

Defined in: [src/registries/InventoryIds.ts:39](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/InventoryIds.ts#L39)

The type used wherever an item ID is expected.

- **Default** — `string`.
- **Augmented** — the union of the keys of [InventoryItemIds](../interfaces/InventoryItemIds.md).
