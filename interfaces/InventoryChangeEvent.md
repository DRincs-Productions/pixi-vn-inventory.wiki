[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / InventoryChangeEvent

# Interface: InventoryChangeEvent

Defined in: [src/inventory/engine.ts:35](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/inventory/engine.ts#L35)

A notification sent after the inventory state changed.

- `"commit"`: an operation or a transaction was committed.
- `"restore"`: a save or a history step was restored.
- `"clear"`: a new game started (`Game.clear`).

## Properties

### changes

> **changes**: [`InventoryChange`](../type-aliases/InventoryChange.md)[]

Defined in: [src/inventory/engine.ts:37](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/inventory/engine.ts#L37)

***

### reason

> **reason**: `"commit"` \| `"restore"` \| `"clear"`

Defined in: [src/inventory/engine.ts:36](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/inventory/engine.ts#L36)
