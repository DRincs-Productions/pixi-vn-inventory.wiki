[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / RestorePolicy

# Type Alias: RestorePolicy

> **RestorePolicy** = `"strict"` \| `"report"`

Defined in: [src/inventory/persistence.ts:22](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/inventory/persistence.ts#L22)

What happens when a restored save (or history step) breaks the current definitions — unknown
owners or items, a unique item owned twice, a maxStack exceeded, invalid mutable properties:

- `"strict"` (default): the restore throws an `InventoryError` with code `invalid_state` and the
  current state is kept.
- `"report"`: the state is installed anyway (stock is never deleted), the problems are logged
  and can be listed with `inventory.validateAll()`; invalid or unknown mutable definition
  properties are dropped.

A save that is not an inventory state at all always throws.
