[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / RestockCandidate

# Interface: RestockCandidate

Defined in: [src/shop/ShopBaseModel.ts:54](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/shop/ShopBaseModel.ts#L54)

An item the shop is missing, used by the restock.

## Properties

### cost

> `readonly` **cost**: `number`

Defined in: [src/shop/ShopBaseModel.ts:60](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/shop/ShopBaseModel.ts#L60)

The cost of one unit.

***

### id

> `readonly` **id**: `string`

Defined in: [src/shop/ShopBaseModel.ts:55](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/shop/ShopBaseModel.ts#L55)

***

### missing

> `readonly` **missing**: `number`

Defined in: [src/shop/ShopBaseModel.ts:57](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/shop/ShopBaseModel.ts#L57)

Units missing to reach the target (bounded by maxStack and uniqueness).

***

### target

> `readonly` **target**: `number`

Defined in: [src/shop/ShopBaseModel.ts:58](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/shop/ShopBaseModel.ts#L58)
