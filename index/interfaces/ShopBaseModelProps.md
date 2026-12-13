[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopBaseModelProps

# Interface: ShopBaseModelProps

Defined in: [src/shop/ShopBaseModel.ts:32](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L32)

The properties of [ShopBaseModel](../classes/ShopBaseModel.md).

## Properties

### categoryInterests?

> `optional` **categoryInterests?**: `Record`\<`string`, `number`\>

Defined in: [src/shop/ShopBaseModel.ts:48](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L48)

Initial category → commercial percentage.

***

### categoryTargets?

> `optional` **categoryTargets?**: `Record`\<`string`, `number`\>

Defined in: [src/shop/ShopBaseModel.ts:50](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L50)

Initial category → target quantity, for items not in `products`.

***

### excludedCategories?

> `optional` **excludedCategories?**: `string`[]

Defined in: [src/shop/ShopBaseModel.ts:46](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L46)

Initial categories whose items are removed from the catalog (exclusions win).

***

### includedCategories?

> `optional` **includedCategories?**: `string`[]

Defined in: [src/shop/ShopBaseModel.ts:44](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L44)

Initial categories whose items are added to the catalog.

***

### initialItems?

> `optional` **initialItems?**: `Partial`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:42](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L42)

The items the shop starts with in a new game.

***

### initialMoney?

> `optional` **initialMoney?**: `number`

Defined in: [src/shop/ShopBaseModel.ts:36](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L36)

The money the shop starts with in a new game.

#### Default

```ts
0
```

***

### interest?

> `optional` **interest?**: `number`

Defined in: [src/shop/ShopBaseModel.ts:38](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L38)

The general commercial percentage (0-100).

#### Default

```ts
20
```

***

### name

> **name**: `string`

Defined in: [src/shop/ShopBaseModel.ts:34](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L34)

The display name.

***

### products?

> `optional` **products?**: `Partial`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:40](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L40)

The explicit catalog: item ID → target quantity. Static during play.
