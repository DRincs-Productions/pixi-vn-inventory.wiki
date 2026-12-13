[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / InventoryChange

# Type Alias: InventoryChange

> **InventoryChange** = \{ `current`: `number`; `itemId`: `string`; `ownerId`: `string`; `previous`: `number`; `type`: `"items"`; \} \| \{ `current`: `number`; `ownerId`: `string`; `previous`: `number`; `type`: `"money"`; \} \| \{ `ownerId`: `string`; `type`: `"created"`; \} \| \{ `ownerId`: `string`; `type`: `"removed"`; \}

Defined in: [src/inventory/engine.ts:16](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/inventory/engine.ts#L16)

One committed change, as reported to [InventoryChangeHandler](InventoryChangeHandler.md)s.
