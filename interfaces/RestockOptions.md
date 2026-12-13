[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / RestockOptions

# Interface: RestockOptions

Defined in: [src/registries/interfaces/Shop.ts:72](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/interfaces/Shop.ts#L72)

Options of [Shop.restock](Shop.md#restock).

## Properties

### random?

> `optional` **random?**: () => `number`

Defined in: [src/registries/interfaces/Shop.ts:78](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/interfaces/Shop.ts#L78)

A random number generator returning numbers in `[0, 1)`, used to choose which item to buy
next. Pass a seeded generator for deterministic results.

#### Returns

`number`

#### Default

```ts
Math.random
```
