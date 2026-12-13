[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryChange

# Type Alias: InventoryChange

> **InventoryChange** = \{ `current`: `number`; `itemId`: `string`; `ownerId`: `string`; `previous`: `number`; `type`: `"items"`; \} \| \{ `current`: `number`; `ownerId`: `string`; `previous`: `number`; `type`: `"money"`; \} \| \{ `ownerId`: `string`; `type`: `"created"`; \} \| \{ `ownerId`: `string`; `type`: `"removed"`; \}

Defined in: [src/inventory/engine.ts:16](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/engine.ts#L16)

One committed change, as reported to [InventoryChangeHandler](InventoryChangeHandler.md)s.
