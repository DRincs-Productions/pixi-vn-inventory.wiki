[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopProduct

# Interface: ShopProduct

Defined in: [src/registries/interfaces/Shop.ts:12](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L12)

An item of the shop's effective catalog, with its stock and its prices from the customer's
point of view.

## Properties

### buyPrice

> `readonly` **buyPrice**: `number`

Defined in: [src/registries/interfaces/Shop.ts:21](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L21)

The price per unit the customer pays to buy from the shop.

***

### id

> `readonly` **id**: `string`

Defined in: [src/registries/interfaces/Shop.ts:13](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L13)

***

### interest

> `readonly` **interest**: `number`

Defined in: [src/registries/interfaces/Shop.ts:25](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L25)

The effective commercial percentage used for both prices.

***

### item

> `readonly` **item**: [`Item`](Item.md)

Defined in: [src/registries/interfaces/Shop.ts:15](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L15)

The registered item definition, with its custom properties.

***

### quantity

> `readonly` **quantity**: `number`

Defined in: [src/registries/interfaces/Shop.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L17)

The units the shop currently owns.

***

### sellPrice

> `readonly` **sellPrice**: `number`

Defined in: [src/registries/interfaces/Shop.ts:23](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L23)

The price per unit the customer receives when selling to the shop.

***

### target

> `readonly` **target**: `number`

Defined in: [src/registries/interfaces/Shop.ts:19](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L19)

The stock the shop aims to hold (restock target and purchase limit).
