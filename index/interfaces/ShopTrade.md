[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopTrade

# Interface: ShopTrade

Defined in: [src/registries/interfaces/Shop.ts:60](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L60)

A trade to validate with [Shop.validateTrade](Shop.md#validatetrade).

## Properties

### customerId

> `readonly` **customerId**: `string`

Defined in: [src/registries/interfaces/Shop.ts:64](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L64)

***

### items

> `readonly` **items**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/registries/interfaces/Shop.ts:66](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L66)

The traded items and quantities.

***

### shopId

> `readonly` **shopId**: `string`

Defined in: [src/registries/interfaces/Shop.ts:63](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L63)

***

### total

> `readonly` **total**: `number`

Defined in: [src/registries/interfaces/Shop.ts:68](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L68)

The total price of the trade.

***

### type

> `readonly` **type**: `"buy"` \| `"sell"`

Defined in: [src/registries/interfaces/Shop.ts:62](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L62)

`"buy"`: the customer buys from the shop; `"sell"`: the customer sells to the shop.
