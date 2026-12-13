[**@drincs/pixi-vn-inventory**](../../../../index.md)

***

[@drincs/pixi-vn-inventory](../../../../globals.md) / [RegisteredItems](../index.md) / get

# Function: get()

> **get**\<`T`\>(`id`): `T` \| `undefined`

Defined in: [src/registries/RegisteredItems.ts:142](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/RegisteredItems.ts#L142)

Get a registered item by ID.

## Type Parameters

### T

`T` *extends* [`Item`](../../../../interfaces/Item.md) = [`Item`](../../../../interfaces/Item.md)

## Parameters

### id

`string`

## Returns

`T` \| `undefined`

The item, or `undefined` when it is not registered.

## Example

```ts
const sword = RegisteredItems.get<MyItem>("sword");
```
