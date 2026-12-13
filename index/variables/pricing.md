[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / pricing

# Variable: pricing

> `const` **pricing**: `object`

Defined in: [src/shop/pricing.ts:13](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/pricing.ts#L13)

The standard pricing policy. With `V` = current `item.value` and `i` = effective interest / 100:

| Price | Formula | Rounding |
| --- | --- | --- |
| Customer buys from the shop | `V * (1 + i)` | up (`ceil`) |
| Customer sells to the shop | `V * (1 - i)` | down (`floor`), never below 0 |
| Restock cost per unit | `V` | up (`ceil`) |

Money is an integer; rounding always favors the shop, so the shop never loses money to
rounding. Prices are per unit; a quantity multiplies the unit price.

## Type Declaration

### buyUnitPrice()

> **buyUnitPrice**(`value`, `interest`): `number`

The price per unit a customer pays to buy from a shop.

#### Parameters

##### value

`number`

##### interest

`number`

#### Returns

`number`

### restockUnitCost()

> **restockUnitCost**(`value`): `number`

The price per unit a shop pays when restocking.

#### Parameters

##### value

`number`

#### Returns

`number`

### sellUnitPrice()

> **sellUnitPrice**(`value`, `interest`): `number`

The price per unit a customer receives when selling to a shop.

#### Parameters

##### value

`number`

##### interest

`number`

#### Returns

`number`
