[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / getInventoryGameInfo

# Function: getInventoryGameInfo()

> **getInventoryGameInfo**(): [`InventoryGameInfo`](../interfaces/InventoryGameInfo.md)

Defined in: [src/registries/info.ts:104](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L104)

Serializable information about every registered item and shop: definitions, current mutable
properties, configured initial inventories and effective catalogs. It contains no stock or
balance: use the `inventory` namespace (or the testing bridge) for the live state.

## Returns

[`InventoryGameInfo`](../interfaces/InventoryGameInfo.md)
