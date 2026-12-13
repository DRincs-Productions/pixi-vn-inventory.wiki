[**@drincs/pixi-vn-inventory**](../../../../index.md)

***

[@drincs/pixi-vn-inventory](../../../../globals.md) / [RegisteredShops](../index.md) / add

# Function: add()

> **add**(...`shops`): `void`

Defined in: [src/registries/RegisteredShops.ts:121](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/RegisteredShops.ts#L121)

Register one or more shops. Items in their catalogs and initial items must be registered
first. Registration does not apply the initial money and items: a shop reads as its initial
configuration until its inventory changes for the first time in a game.

Plain data properties `interest`, `includedCategories`, `excludedCategories`,
`categoryInterests` and `categoryTargets` become persistent and validated; `id`, `name`,
`products`, `initialMoney` and `initialItems` become read-only.

## Parameters

### shops

...([`Shop`](../../../../interfaces/Shop.md) \| [`Shop`](../../../../interfaces/Shop.md)[])[]

## Returns

`void`

## Throws

When a shop is invalid, its ID is already used by another shop or by
a registered character, or an item it refers to is not registered.

## Example

```ts
const market = new ShopBaseModel("market", {
    name: "Supermarket",
    initialMoney: 1000,
    products: { apple: 100 },
    initialItems: { apple: 20 },
});
RegisteredShops.add(market);
```
