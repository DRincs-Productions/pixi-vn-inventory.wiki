[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / InventoryResult

# Type Alias: InventoryResult

> **InventoryResult** = \{ `success`: `true`; \} \| [`InventoryFailure`](../interfaces/InventoryFailure.md)

Defined in: [src/registries/errors.ts:82](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/errors.ts#L82)

The result of every inventory and shop mutation and preflight check (`can*`).

Operations never throw for invalid input or broken rules: they return a failure and leave the
state unchanged. Check `success` (a result object is always truthy).

## Example

```ts
const result = inventory.addItem("mc", "apple", 2);
if (!result.success) {
    console.warn(result.code, result.message);
}
```
