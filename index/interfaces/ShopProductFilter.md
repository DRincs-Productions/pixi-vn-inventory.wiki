[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopProductFilter

# Interface: ShopProductFilter

Defined in: [src/registries/interfaces/Shop.ts:31](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L31)

Options of [Shop.getItems](Shop.md#getitems).

## Properties

### categories?

> `optional` **categories?**: `string` \| readonly `string`[]

Defined in: [src/registries/interfaces/Shop.ts:39](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L39)

Only items with at least one (`"any"`, default) or all (`"all"`) of these categories.

***

### categoryMatch?

> `optional` **categoryMatch?**: `"any"` \| `"all"`

Defined in: [src/registries/interfaces/Shop.ts:41](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L41)

#### Default

```ts
"any"
```

***

### includeOutOfStock?

> `optional` **includeOutOfStock?**: `boolean`

Defined in: [src/registries/interfaces/Shop.ts:37](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L37)

Also list catalog items the shop currently does not have in stock (useful to show what the
shop would buy).

#### Default

```ts
false
```

***

### predicate?

> `optional` **predicate?**: (`product`) => `boolean`

Defined in: [src/registries/interfaces/Shop.ts:47](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L47)

A developer-defined filter. It can only narrow the built-in results, and it must not
change the game state. It is for presentation only: to forbid a trade use
[Shop.validateTrade](Shop.md#validatetrade).

#### Parameters

##### product

[`ShopProduct`](ShopProduct.md)

#### Returns

`boolean`
