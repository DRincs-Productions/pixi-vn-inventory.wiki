[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / VisibilityOptions

# Interface: VisibilityOptions

Defined in: [src/inventory/inventory.ts:41](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/inventory.ts#L41)

Options of the reads that list or count items.

## Extended by

- [`InventoryItemFilter`](InventoryItemFilter.md)

## Properties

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
