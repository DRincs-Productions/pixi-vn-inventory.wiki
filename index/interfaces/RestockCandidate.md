[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / RestockCandidate

# Interface: RestockCandidate

Defined in: [src/shop/ShopBaseModel.ts:54](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L54)

An item the shop is missing, used by the restock.

## Properties

### cost

> `readonly` **cost**: `number`

Defined in: [src/shop/ShopBaseModel.ts:60](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L60)

The cost of one unit.

***

### id

> `readonly` **id**: `string`

Defined in: [src/shop/ShopBaseModel.ts:55](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L55)

***

### missing

> `readonly` **missing**: `number`

Defined in: [src/shop/ShopBaseModel.ts:57](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L57)

Units missing to reach the target (bounded by maxStack and uniqueness).

***

### target

> `readonly` **target**: `number`

Defined in: [src/shop/ShopBaseModel.ts:58](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L58)
