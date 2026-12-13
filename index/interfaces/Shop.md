[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / Shop

# Interface: Shop

Defined in: [src/registries/interfaces/Shop.ts:93](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L93)

The contract of a shop. Extend `ShopBaseModel` instead of implementing it from scratch: stock
and money always come from the `inventory` namespace (the shop ID is the owner ID).

## Properties

### categoryInterests

> **categoryInterests**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/registries/interfaces/Shop.ts:114](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L114)

Category → commercial percentage; the highest matching one replaces `interest`.

***

### categoryTargets

> **categoryTargets**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/registries/interfaces/Shop.ts:116](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L116)

Category → target quantity for items not in `products`; the highest matching one wins.

***

### excludedCategories

> **excludedCategories**: readonly `string`[]

Defined in: [src/registries/interfaces/Shop.ts:112](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L112)

Items with any of these categories are removed from the catalog (exclusions win).

***

### id

> `readonly` **id**: `string`

Defined in: [src/registries/interfaces/Shop.ts:95](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L95)

The stable identifier: also the owner ID of the shop's inventory.

***

### includedCategories

> **includedCategories**: readonly `string`[]

Defined in: [src/registries/interfaces/Shop.ts:110](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L110)

Items with at least one of these categories are added to the catalog.

***

### initialItems?

> `readonly` `optional` **initialItems?**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/registries/interfaces/Shop.ts:108](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L108)

The items the shop starts with in a new game.

***

### initialMoney?

> `readonly` `optional` **initialMoney?**: `number`

Defined in: [src/registries/interfaces/Shop.ts:106](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L106)

The money the shop starts with in a new game.

***

### interest

> **interest**: `number`

Defined in: [src/registries/interfaces/Shop.ts:102](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L102)

The general commercial percentage, from 0 to 100.

#### Default

```ts
20
```

***

### money

> `readonly` **money**: `number`

Defined in: [src/registries/interfaces/Shop.ts:118](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L118)

The current money of the shop.

***

### name

> `readonly` **name**: `string`

Defined in: [src/registries/interfaces/Shop.ts:97](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L97)

The display name.

***

### products

> `readonly` **products**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/registries/interfaces/Shop.ts:104](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L104)

The explicit catalog: item ID → target quantity. Static during play.

## Methods

### buy()

> **buy**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:126](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L126)

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### buyItems()

> **buyItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:128](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L128)

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### canBuy()

> **canBuy**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:122](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L122)

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### canBuyItems()

> **canBuyItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:124](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L124)

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### canSell()

> **canSell**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:123](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L123)

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### canSellItems()

> **canSellItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:125](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L125)

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### getBuyPrice()

> **getBuyPrice**(`itemId`, `quantity?`): `number` \| `undefined`

Defined in: [src/registries/interfaces/Shop.ts:120](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L120)

#### Parameters

##### itemId

`string`

##### quantity?

`number`

#### Returns

`number` \| `undefined`

***

### getEffectiveCatalog()

> **getEffectiveCatalog**(): [`ShopCatalogEntry`](ShopCatalogEntry.md)[]

Defined in: [src/registries/interfaces/Shop.ts:131](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L131)

#### Returns

[`ShopCatalogEntry`](ShopCatalogEntry.md)[]

***

### getInterest()

> **getInterest**(`itemId`): `number`

Defined in: [src/registries/interfaces/Shop.ts:133](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L133)

#### Parameters

##### itemId

`string`

#### Returns

`number`

***

### getItems()

> **getItems**(`filter?`): [`ShopProduct`](ShopProduct.md)[]

Defined in: [src/registries/interfaces/Shop.ts:119](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L119)

#### Parameters

##### filter?

[`ShopProductFilter`](ShopProductFilter.md)

#### Returns

[`ShopProduct`](ShopProduct.md)[]

***

### getMissingItems()

> **getMissingItems**(): `object`[]

Defined in: [src/registries/interfaces/Shop.ts:130](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L130)

#### Returns

`object`[]

***

### getSellPrice()

> **getSellPrice**(`itemId`, `quantity?`): `number` \| `undefined`

Defined in: [src/registries/interfaces/Shop.ts:121](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L121)

#### Parameters

##### itemId

`string`

##### quantity?

`number`

#### Returns

`number` \| `undefined`

***

### getTarget()

> **getTarget**(`itemId`): `number`

Defined in: [src/registries/interfaces/Shop.ts:134](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L134)

#### Parameters

##### itemId

`string`

#### Returns

`number`

***

### isEligible()

> **isEligible**(`itemId`): `boolean`

Defined in: [src/registries/interfaces/Shop.ts:132](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L132)

#### Parameters

##### itemId

`string`

#### Returns

`boolean`

***

### restock()

> **restock**(`options?`): [`RestockResult`](../type-aliases/RestockResult.md)

Defined in: [src/registries/interfaces/Shop.ts:135](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L135)

#### Parameters

##### options?

[`RestockOptions`](RestockOptions.md)

#### Returns

[`RestockResult`](../type-aliases/RestockResult.md)

***

### sell()

> **sell**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:127](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L127)

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### sellItems()

> **sellItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/registries/interfaces/Shop.ts:129](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L129)

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### validateTrade()?

> `optional` **validateTrade**(`trade`): [`InventoryResult`](../type-aliases/InventoryResult.md) \| `undefined`

Defined in: [src/registries/interfaces/Shop.ts:140](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/interfaces/Shop.ts#L140)

Optional custom eligibility rule, checked by preflights and by committed trades (single and
batch) after every built-in rule. Return a failure (see `failure`) to reject the trade.

#### Parameters

##### trade

[`ShopTrade`](ShopTrade.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md) \| `undefined`
