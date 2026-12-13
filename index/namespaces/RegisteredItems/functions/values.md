[**@drincs/pixi-vn-inventory**](../../../../index.md)

***

[@drincs/pixi-vn-inventory](../../../../modules.md) / [index](../../../index.md) / [RegisteredItems](../index.md) / values

# Function: values()

> **values**\<`T`\>(`filter?`): `T`[]

Defined in: [src/registries/RegisteredItems.ts:164](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredItems.ts#L164)

List registered definitions, locked ones included, optionally filtered.

## Type Parameters

### T

`T` *extends* [`Item`](../../../interfaces/Item.md) = [`Item`](../../../interfaces/Item.md)

## Parameters

### filter?

[`ItemFilter`](../../../interfaces/ItemFilter.md)\<`T`\>

## Returns

`T`[]

## Example

```ts
const weapons = RegisteredItems.values({ categories: "weapons" });
const steelWeapons = RegisteredItems.values({ categories: ["weapons", "steel"], categoryMatch: "all" });
```
