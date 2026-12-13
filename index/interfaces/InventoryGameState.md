[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryGameState

# Interface: InventoryGameState

Defined in: [src/registries/state.ts:15](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L15)

The game state of the inventory system: everything it keeps outside the item and shop
definitions. It is saved with the game, rewound when the player goes back and reset when a new
game starts.

## Properties

### initializedShops

> **initializedShops**: `string`[]

Defined in: [src/registries/state.ts:22](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L22)

The shops whose initial money and items were already applied. Until then a shop reads as
its initial configuration.

***

### items

> **items**: `Record`\<`string`, `Record`\<`string`, `unknown`\>\>

Defined in: [src/registries/state.ts:24](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L24)

Changed mutable item properties (`value`, `unlocked`, `categories`) by item ID.

***

### owners

> **owners**: `Record`\<`string`, [`InventoryEntry`](InventoryEntry.md)\>

Defined in: [src/registries/state.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L17)

Money and items by owner ID. Empty inventories are not stored.

***

### shops

> **shops**: `Record`\<`string`, `Record`\<`string`, `unknown`\>\>

Defined in: [src/registries/state.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L26)

Changed mutable shop properties (interest and category rules) by shop ID.
