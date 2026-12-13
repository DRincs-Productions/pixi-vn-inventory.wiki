[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [ink](../index.md) / createInventoryHandler

# Function: createInventoryHandler()

> **createInventoryHandler**(`options?`): `void`

Defined in: [src/ink/inventoryHandler.ts:73](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/ink/inventoryHandler.ts#L73)

Registers the Ink hashtag commands and variables of the inventory system. Every command goes
through the public `inventory`, item and shop APIs, with their validation and transactions.

| Command | Effect |
| --- | --- |
| `# add item <item> to <owner> [quantity <n>]` | `inventory.addItem` |
| `# remove item <item> from <owner> [quantity <n>]` | `inventory.removeItem` |
| `# transfer item <item> from <owner> to <owner> [quantity <n>]` | `inventory.transferItem` |
| `# add money <n> to <owner>` / `# remove money <n> from <owner>` / `# set money <n> to <owner>` | money |
| `# transfer money <n> from <owner> to <owner>` | `inventory.transferMoney` |
| `# unlock item <item>` / `# lock item <item>` | `item.unlocked` |
| `# edit item <item> value <n>` | `item.value` |
| `# add category <category> to item <item>` / `# remove category <category> from item <item>` | `item.categories` |
| `# buy item <item> from <shop> [quantity <n>] [customer <owner>]` | `shop.buy` |
| `# sell item <item> to <shop> [quantity <n>] [customer <owner>]` | `shop.sell` |
| `# restock shop <shop>` / `# restock shops` | `inventory.restockShop` / `restockAllShops` |
| `# include category <category> in shop <shop>` (also `exclude`, `reset`) | category rules |
| `# edit shop <shop> interest <n>` | `shop.interest` |
| `# set category <category> interest <n> in shop <shop>` (also `target`) | category settings |

Variables (read with `{...}` in ink): `<owner>_money`, `<owner>_quantity_<item>`,
`<owner>_category_<category>` (visible units of a category), `<item>_unlocked`, `<item>_value`,
`<shop>_buy_price_<item>`, `<shop>_sell_price_<item>`.

## Parameters

### options?

[`InventoryHandlerOptions`](../interfaces/InventoryHandlerOptions.md) = `{}`

## Returns

`void`

## Example

```ts
import { createInventoryHandler } from "@drincs/pixi-vn-inventory/ink";
import { inventoryItemIds, inventoryShopIds } from "./inventory.keys.gen";

createInventoryHandler({ customerId: "mc", itemIds: inventoryItemIds, shopIds: inventoryShopIds });
```
