[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryResult

# Type Alias: InventoryResult

> **InventoryResult** = \{ `success`: `true`; \} \| [`InventoryFailure`](../interfaces/InventoryFailure.md)

Defined in: [src/registries/errors.ts:82](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/errors.ts#L82)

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
