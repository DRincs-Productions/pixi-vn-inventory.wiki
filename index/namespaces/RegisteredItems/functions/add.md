[**@drincs/pixi-vn-inventory**](../../../../index.md)

***

[@drincs/pixi-vn-inventory](../../../../modules.md) / [index](../../../index.md) / [RegisteredItems](../index.md) / add

# Function: add()

> **add**(...`items`): `void`

Defined in: [src/registries/RegisteredItems.ts:77](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L77)

Register one or more item definitions. Plain objects, custom classes and `ItemBaseModel`
subclasses keep their identity, methods and custom properties. Registration does not give
the item to anyone.

Plain data properties `value`, `unlocked` and `categories` become persistent (saved with the
game, rewound on go-back, reset on a new game) and validated; `id`, `name`, `unique`,
`tradable` and `maxStack` become read-only.

## Parameters

### items

...([`Item`](../../../interfaces/Item.md) \| [`Item`](../../../interfaces/Item.md)[])[]

## Returns

`void`

## Throws

When a definition is invalid or another definition already uses
its ID. Registering the same object twice is allowed.

## Example

```ts
RegisteredItems.add([
    { id: "apple", name: "Apple", value: 10, categories: ["food"] },
    new ItemBaseModel("sword", { name: "Sword", value: 120, unique: true }),
]);
```
