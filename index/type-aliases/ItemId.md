[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ItemId

# Type Alias: ItemId

> **ItemId** = \[keyof [`InventoryItemIds`](../interfaces/InventoryItemIds.md)\] *extends* \[`never`\] ? `string` : keyof [`InventoryItemIds`](../interfaces/InventoryItemIds.md)

Defined in: [src/registries/InventoryIds.ts:39](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/InventoryIds.ts#L39)

The type used wherever an item ID is expected.

- **Default** — `string`.
- **Augmented** — the union of the keys of [InventoryItemIds](../interfaces/InventoryItemIds.md).
