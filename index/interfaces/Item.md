[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / Item

# Interface: Item

Defined in: [src/registries/interfaces/Item.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L26)

The contract of an item definition. Plain objects, custom classes and subclasses of
`ItemBaseModel` can all be registered with `RegisteredItems.add`.

| Property | Default | Mutable during play |
| --- | --- | --- |
| `id` | required | no |
| `name` | required | no |
| `value` | required | yes |
| `unique` | `false` | no |
| `tradable` | `true` | no |
| `maxStack` | unset (no limit) | no |
| `unlocked` | `true` | yes |
| `categories` | `[]` | yes |

Changes to the mutable properties are saved with the game, rewound when the player goes back
and reset when a new game starts.

## Example

```ts
RegisteredItems.add({ id: "apple", name: "Apple", value: 10, categories: ["food"] });
```

## Properties

### categories?

> `optional` **categories?**: readonly `string`[]

Defined in: [src/registries/interfaces/Item.ts:59](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L59)

Category aliases (tags) of the item, such as `["weapons", "steel"]`. Assign a new array to
change them: the returned array is read-only.

#### Default

```ts
[]
```

***

### id

> `readonly` **id**: `string`

Defined in: [src/registries/interfaces/Item.ts:28](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L28)

The stable identifier, used everywhere to refer to the item.

***

### maxStack?

> `readonly` `optional` **maxStack?**: `number`

Defined in: [src/registries/interfaces/Item.ts:47](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L47)

The maximum total quantity of this item in **one** inventory. Unset means no limit.

***

### name

> `readonly` **name**: `string`

Defined in: [src/registries/interfaces/Item.ts:30](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L30)

The display name.

***

### tradable?

> `readonly` `optional` **tradable?**: `boolean`

Defined in: [src/registries/interfaces/Item.ts:43](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L43)

When `false` the item cannot be bought, sold or restocked by shops. Ordinary transfers are
still allowed.

#### Default

```ts
true
```

***

### unique?

> `readonly` `optional` **unique?**: `boolean`

Defined in: [src/registries/interfaces/Item.ts:37](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L37)

At most one unit can exist in the whole game (characters and shops included).

#### Default

```ts
false
```

***

### unlocked?

> `optional` **unlocked?**: `boolean`

Defined in: [src/registries/interfaces/Item.ts:53](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L53)

When `false` the item is hidden from ordinary listings and cannot be traded or restocked.
Owned units are kept.

#### Default

```ts
true
```

***

### value

> **value**: `number`

Defined in: [src/registries/interfaces/Item.ts:32](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Item.ts#L32)

The reference economic value: finite and non-negative. It is not a shop price.
