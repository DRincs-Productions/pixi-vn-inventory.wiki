[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ItemFilter

# Interface: ItemFilter\<T\>

Defined in: [src/registries/RegisteredItems.ts:16](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L16)

Filter of item definitions. Every set field must match.

## Type Parameters

### T

`T` *extends* [`Item`](Item.md) = [`Item`](Item.md)

## Properties

### categories?

> `optional` **categories?**: `string` \| readonly `string`[]

Defined in: [src/registries/RegisteredItems.ts:21](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L21)

One or more category aliases.

***

### categoryMatch?

> `optional` **categoryMatch?**: `"any"` \| `"all"`

Defined in: [src/registries/RegisteredItems.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L26)

`"any"`: the item has at least one of the categories; `"all"`: it has every one.

#### Default

```ts
"any"
```

***

### predicate?

> `optional` **predicate?**: (`item`) => `boolean`

Defined in: [src/registries/RegisteredItems.ts:28](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L28)

A custom condition, with access to the definition and its custom properties.

#### Parameters

##### item

`T`

#### Returns

`boolean`

***

### tradable?

> `optional` **tradable?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L17)

***

### unique?

> `optional` **unique?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:18](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L18)

***

### unlocked?

> `optional` **unlocked?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:19](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L19)
