[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / getInventoryGameInfo

# Function: getInventoryGameInfo()

> **getInventoryGameInfo**(): [`InventoryGameInfo`](../interfaces/InventoryGameInfo.md)

Defined in: [src/registries/info.ts:104](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/info.ts#L104)

Serializable information about every registered item and shop: definitions, current mutable
properties, configured initial inventories and effective catalogs. It contains no stock or
balance: use the `inventory` namespace (or the testing bridge) for the live state.

## Returns

[`InventoryGameInfo`](../interfaces/InventoryGameInfo.md)
