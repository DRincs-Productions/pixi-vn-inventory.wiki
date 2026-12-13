[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / createSeededRandom

# Function: createSeededRandom()

> **createSeededRandom**(`seed`): () => `number`

Defined in: [src/utils/random.ts:10](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/utils/random.ts#L10)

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
