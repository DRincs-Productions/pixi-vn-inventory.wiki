[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryChangeEvent

# Interface: InventoryChangeEvent

Defined in: [src/inventory/engine.ts:35](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/engine.ts#L35)

A notification sent after the inventory state changed.

- `"commit"`: an operation or a transaction was committed.
- `"restore"`: a save or a history step was restored.
- `"clear"`: a new game started (`Game.clear`).

## Properties

### changes

> **changes**: [`InventoryChange`](../type-aliases/InventoryChange.md)[]

Defined in: [src/inventory/engine.ts:37](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/engine.ts#L37)

***

### reason

> **reason**: `"commit"` \| `"restore"` \| `"clear"`

Defined in: [src/inventory/engine.ts:36](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/engine.ts#L36)
