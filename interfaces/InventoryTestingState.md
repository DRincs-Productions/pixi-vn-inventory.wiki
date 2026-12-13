[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / InventoryTestingState

# Interface: InventoryTestingState

Defined in: [src/testing.ts:38](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/testing.ts#L38)

A serializable snapshot of the whole inventory system, hidden stock included.

## Properties

### items

> **items**: [`ItemInfo`](ItemInfo.md)[]

Defined in: [src/testing.ts:42](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/testing.ts#L42)

Every registered item with its current properties.

***

### owners

> **owners**: `Record`\<`string`, [`InventorySnapshot`](InventorySnapshot.md)\>

Defined in: [src/testing.ts:40](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/testing.ts#L40)

Money and items by owner (locked items included).

***

### shops

> **shops**: [`ShopTestingInfo`](ShopTestingInfo.md)[]

Defined in: [src/testing.ts:44](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/testing.ts#L44)

Every registered shop with its current settings, stock and prices.
