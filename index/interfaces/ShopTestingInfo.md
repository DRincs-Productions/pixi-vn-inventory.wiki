[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopTestingInfo

# Interface: ShopTestingInfo

Defined in: [src/testing.ts:22](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/testing.ts#L22)

Live, serializable information about a shop.

## Extends

- [`ShopInfo`](ShopInfo.md)

## Properties

### catalog

> **catalog**: [`ShopCatalogEntry`](ShopCatalogEntry.md)[]

Defined in: [src/registries/info.ts:25](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L25)

The effective catalog with its targets.

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`catalog`](ShopInfo.md#catalog)

***

### categoryInterests

> **categoryInterests**: `Record`\<`string`, `number`\>

Defined in: [src/registries/info.ts:22](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L22)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`categoryInterests`](ShopInfo.md#categoryinterests)

***

### categoryTargets

> **categoryTargets**: `Record`\<`string`, `number`\>

Defined in: [src/registries/info.ts:23](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L23)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`categoryTargets`](ShopInfo.md#categorytargets)

***

### excludedCategories

> **excludedCategories**: `string`[]

Defined in: [src/registries/info.ts:21](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L21)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`excludedCategories`](ShopInfo.md#excludedcategories)

***

### id

> **id**: `string`

Defined in: [src/registries/info.ts:14](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L14)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`id`](ShopInfo.md#id)

***

### includedCategories

> **includedCategories**: `string`[]

Defined in: [src/registries/info.ts:20](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L20)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`includedCategories`](ShopInfo.md#includedcategories)

***

### initialItems

> **initialItems**: `Record`\<`string`, `number`\>

Defined in: [src/registries/info.ts:19](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L19)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`initialItems`](ShopInfo.md#initialitems)

***

### initialMoney

> **initialMoney**: `number`

Defined in: [src/registries/info.ts:18](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L18)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`initialMoney`](ShopInfo.md#initialmoney)

***

### interest

> **interest**: `number`

Defined in: [src/registries/info.ts:16](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L16)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`interest`](ShopInfo.md#interest)

***

### listing

> **listing**: `object`[]

Defined in: [src/testing.ts:27](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/testing.ts#L27)

The products listed by `shop.getItems({ includeOutOfStock: true })`.

#### buyPrice

> **buyPrice**: `number`

#### id

> **id**: `string`

#### interest

> **interest**: `number`

#### quantity

> **quantity**: `number`

#### sellPrice

> **sellPrice**: `number`

#### target

> **target**: `number`

***

### money

> **money**: `number`

Defined in: [src/testing.ts:23](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/testing.ts#L23)

***

### name

> **name**: `string`

Defined in: [src/registries/info.ts:15](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L15)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`name`](ShopInfo.md#name)

***

### products

> **products**: `Record`\<`string`, `number`\>

Defined in: [src/registries/info.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/info.ts#L17)

#### Inherited from

[`ShopInfo`](ShopInfo.md).[`products`](ShopInfo.md#products)

***

### stock

> **stock**: `Record`\<`string`, `number`\>

Defined in: [src/testing.ts:25](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/testing.ts#L25)

All the shop's stock, locked items included.
