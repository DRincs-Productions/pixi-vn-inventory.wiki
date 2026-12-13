[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / createSeededRandom

# Function: createSeededRandom()

> **createSeededRandom**(`seed`): () => `number`

Defined in: [src/utils/random.ts:10](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/utils/random.ts#L10)

Create a deterministic random number generator (mulberry32) returning numbers in `[0, 1)`.
Pass it to `shop.restock({ random })` for a reproducible restock.

## Parameters

### seed

`number`

Any integer.

## Returns

() => `number`

## Example

```ts
inventory.restockAllShops({ random: createSeededRandom(day) });
```
