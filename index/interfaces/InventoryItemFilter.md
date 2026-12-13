[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryItemFilter

# Interface: InventoryItemFilter\<T\>

Defined in: [src/inventory/inventory.ts:54](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/inventory.ts#L54)

Filter of [inventory.getItems](../variables/inventory.md#getitems). Every set field must match.

## Extends

- `Omit`\<[`ItemFilter`](ItemFilter.md)\<`T`\>, `"predicate"`\>
- [`VisibilityOptions`](VisibilityOptions.md)

## Type Parameters

### T

`T` *extends* [`Item`](Item.md) = [`Item`](Item.md)

## Properties

### categories?

> `optional` **categories?**: `string` \| readonly `string`[]

Defined in: [src/registries/RegisteredItems.ts:21](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L21)

One or more category aliases.

#### Inherited from

`Omit.categories`

***

### categoryMatch?

> `optional` **categoryMatch?**: `"any"` \| `"all"`

Defined in: [src/registries/RegisteredItems.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L26)

`"any"`: the item has at least one of the categories; `"all"`: it has every one.

#### Default

```ts
"any"
```

#### Inherited from

`Omit.categoryMatch`

***

### includeLocked?

> `optional` **includeLocked?**: `boolean`

Defined in: [src/inventory/inventory.ts:48](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/inventory.ts#L48)

Include locked items (`unlocked: false`). Ordinary listings, snapshots and statistics hide
them; reads by item ID (`getQuantity`, `hasItem`, `findOwners`, `getTotalQuantity`) always
see them.

#### Default

```ts
false
```

#### Inherited from

[`VisibilityOptions`](VisibilityOptions.md).[`includeLocked`](VisibilityOptions.md#includelocked)

***

### predicate?

> `optional` **predicate?**: (`item`, `quantity`) => `boolean`

Defined in: [src/inventory/inventory.ts:58](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/inventory.ts#L58)

A custom condition with access to the definition (and its custom properties).

#### Parameters

##### item

`T`

##### quantity

`number`

#### Returns

`boolean`

***

### tradable?

> `optional` **tradable?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L17)

#### Inherited from

`Omit.tradable`

***

### unique?

> `optional` **unique?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:18](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L18)

#### Inherited from

`Omit.unique`

***

### unlocked?

> `optional` **unlocked?**: `boolean`

Defined in: [src/registries/RegisteredItems.ts:19](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L19)

#### Inherited from

`Omit.unlocked`
