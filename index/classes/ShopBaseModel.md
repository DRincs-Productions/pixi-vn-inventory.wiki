[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopBaseModel

# Class: ShopBaseModel

Defined in: [src/shop/ShopBaseModel.ts:95](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L95)

The default extensible implementation of [Shop](../interfaces/Shop.md). Its stock and money live in the
`inventory` namespace (owner ID = shop ID): every read, check and change goes through it, and
trades and restocks are committed with `inventory.transaction`.

- **Catalog** — an item is offered if it is in `products` or has one of `includedCategories`,
  and has none of `excludedCategories` (exclusions win). Locked and non-tradable items are
  never traded.
- **Targets** — `products[id]`, otherwise the highest `categoryTargets` value among the item's
  categories, otherwise 0 (the shop sells its stock but does not buy or restock the item).
- **Prices** — see `pricing`. The commercial percentage is the highest `categoryInterests` value
  among the item's categories, otherwise `interest`.

`interest` and the category rules are persistent (saved, rewound, reset on a new game).

## Example

```ts
const blacksmith = new ShopBaseModel("blacksmith", {
    name: "Blacksmith",
    initialMoney: 500,
    products: { sword: 1 },
    includedCategories: ["steel"],
    categoryTargets: { steel: 5 },
    categoryInterests: { weapons: 35 },
});
RegisteredShops.add(blacksmith);

blacksmith.buy("mc", "sword"); // the player buys a sword
inventory.restockShop("blacksmith"); // e.g. when a new day starts
```

## Extends

- [`ShopStoredClass`](ShopStoredClass.md)

## Implements

- [`Shop`](../interfaces/Shop.md)

## Constructors

### Constructor

> **new ShopBaseModel**(`id`, `props`): `ShopBaseModel`

Defined in: [src/shop/ShopBaseModel.ts:100](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L100)

#### Parameters

##### id

`string`

The unique, stable identifier of the shop (also its inventory owner ID).

##### props

[`ShopBaseModelProps`](../interfaces/ShopBaseModelProps.md)

The properties of the shop.

#### Returns

`ShopBaseModel`

#### Overrides

[`ShopStoredClass`](ShopStoredClass.md).[`constructor`](ShopStoredClass.md#constructor)

## Properties

### defaultCategoryInterests

> `readonly` **defaultCategoryInterests**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:174](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L174)

***

### defaultCategoryTargets

> `readonly` **defaultCategoryTargets**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:186](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L186)

***

### defaultExcludedCategories

> `readonly` **defaultExcludedCategories**: readonly `string`[]

Defined in: [src/shop/ShopBaseModel.ts:162](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L162)

***

### defaultIncludedCategories

> `readonly` **defaultIncludedCategories**: readonly `string`[]

Defined in: [src/shop/ShopBaseModel.ts:150](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L150)

***

### defaultInterest

> `readonly` **defaultInterest**: `number`

Defined in: [src/shop/ShopBaseModel.ts:141](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L141)

***

### id

> `readonly` **id**: `string`

Defined in: [src/shop/ShopBaseModel.ts:128](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L128)

The stable identifier: also the owner ID of the shop's inventory.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`id`](../interfaces/Shop.md#id)

#### Overrides

[`ShopStoredClass`](ShopStoredClass.md).[`id`](ShopStoredClass.md#id)

***

### initialItems

> `readonly` **initialItems**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:131](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L131)

The items the shop starts with in a new game.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`initialItems`](../interfaces/Shop.md#initialitems)

***

### initialMoney

> `readonly` **initialMoney**: `number`

Defined in: [src/shop/ShopBaseModel.ts:132](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L132)

The money the shop starts with in a new game.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`initialMoney`](../interfaces/Shop.md#initialmoney)

***

### name

> `readonly` **name**: `string`

Defined in: [src/shop/ShopBaseModel.ts:129](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L129)

The display name.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`name`](../interfaces/Shop.md#name)

***

### products

> `readonly` **products**: `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:130](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L130)

The explicit catalog: item ID → target quantity. Static during play.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`products`](../interfaces/Shop.md#products)

## Accessors

### categoryInterests

#### Get Signature

> **get** **categoryInterests**(): `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:176](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L176)

Category → commercial percentage (read-only object: assign a new one).

##### Returns

`Readonly`\<`Record`\<`string`, `number`\>\>

#### Set Signature

> **set** **categoryInterests**(`value`): `void`

Defined in: [src/shop/ShopBaseModel.ts:182](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L182)

Category → commercial percentage; the highest matching one replaces `interest`.

##### Parameters

###### value

`Readonly`\<`Record`\<`string`, `number`\>\> \| `undefined`

##### Returns

`void`

Category → commercial percentage; the highest matching one replaces `interest`.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`categoryInterests`](../interfaces/Shop.md#categoryinterests)

***

### categoryTargets

#### Get Signature

> **get** **categoryTargets**(): `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/shop/ShopBaseModel.ts:188](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L188)

Category → target quantity (read-only object: assign a new one).

##### Returns

`Readonly`\<`Record`\<`string`, `number`\>\>

#### Set Signature

> **set** **categoryTargets**(`value`): `void`

Defined in: [src/shop/ShopBaseModel.ts:194](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L194)

Category → target quantity for items not in `products`; the highest matching one wins.

##### Parameters

###### value

`Readonly`\<`Record`\<`string`, `number`\>\> \| `undefined`

##### Returns

`void`

Category → target quantity for items not in `products`; the highest matching one wins.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`categoryTargets`](../interfaces/Shop.md#categorytargets)

***

### excludedCategories

#### Get Signature

> **get** **excludedCategories**(): readonly `string`[]

Defined in: [src/shop/ShopBaseModel.ts:164](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L164)

Categories whose items leave the catalog, even if listed or included.

##### Returns

readonly `string`[]

#### Set Signature

> **set** **excludedCategories**(`value`): `void`

Defined in: [src/shop/ShopBaseModel.ts:170](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L170)

Items with any of these categories are removed from the catalog (exclusions win).

##### Parameters

###### value

readonly `string`[] \| `undefined`

##### Returns

`void`

Items with any of these categories are removed from the catalog (exclusions win).

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`excludedCategories`](../interfaces/Shop.md#excludedcategories)

***

### includedCategories

#### Get Signature

> **get** **includedCategories**(): readonly `string`[]

Defined in: [src/shop/ShopBaseModel.ts:152](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L152)

Categories whose items join the catalog (read-only array: assign a new one).

##### Returns

readonly `string`[]

#### Set Signature

> **set** **includedCategories**(`value`): `void`

Defined in: [src/shop/ShopBaseModel.ts:158](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L158)

Items with at least one of these categories are added to the catalog.

##### Parameters

###### value

readonly `string`[] \| `undefined`

##### Returns

`void`

Items with at least one of these categories are added to the catalog.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`includedCategories`](../interfaces/Shop.md#includedcategories)

***

### interest

#### Get Signature

> **get** **interest**(): `number`

Defined in: [src/shop/ShopBaseModel.ts:143](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L143)

The general commercial percentage (0-100). `undefined` restores the initial value.

##### Returns

`number`

#### Set Signature

> **set** **interest**(`value`): `void`

Defined in: [src/shop/ShopBaseModel.ts:146](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L146)

The general commercial percentage, from 0 to 100.

##### Default

```ts
20
```

##### Parameters

###### value

`number` \| `undefined`

##### Returns

`void`

The general commercial percentage, from 0 to 100.

#### Default

```ts
20
```

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`interest`](../interfaces/Shop.md#interest)

***

### money

#### Get Signature

> **get** **money**(): `number`

Defined in: [src/shop/ShopBaseModel.ts:231](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L231)

The current money of the shop, from `inventory`.

##### Returns

`number`

The current money of the shop.

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`money`](../interfaces/Shop.md#money)

## Methods

### buy()

> **buy**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:538](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L538)

The customer buys units of an item from the shop: money and item move atomically.

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`buy`](../interfaces/Shop.md#buy)

***

### buyItems()

> **buyItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:546](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L546)

The customer buys several items at once: all or nothing.

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`buyItems`](../interfaces/Shop.md#buyitems)

***

### canBuy()

> **canBuy**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:522](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L522)

Check, without changing anything, whether a customer can buy an item.

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`canBuy`](../interfaces/Shop.md#canbuy)

***

### canBuyItems()

> **canBuyItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:530](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L530)

Check whether a customer can buy several items at once.

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`canBuyItems`](../interfaces/Shop.md#canbuyitems)

***

### canSell()

> **canSell**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:526](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L526)

Check, without changing anything, whether a customer can sell an item to the shop.

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`canSell`](../interfaces/Shop.md#cansell)

***

### canSellItems()

> **canSellItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:534](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L534)

Check whether a customer can sell several items at once.

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`canSellItems`](../interfaces/Shop.md#cansellitems)

***

### checkTradable()

> `protected` **checkTradable**(`itemId`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:300](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L300)

Whether an item can be traded here at all (catalog, unlocked, tradable).

#### Parameters

##### itemId

`string`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### excludeCategory()

> **excludeCategory**(`category`): `void`

Defined in: [src/shop/ShopBaseModel.ts:204](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L204)

Add a category to `excludedCategories` (and remove it from `includedCategories`).

#### Parameters

##### category

`string`

#### Returns

`void`

***

### executeTrade()

> `protected` **executeTrade**(`type`, `customerId`, `items`, `commit`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:497](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L497)

Validate and commit a trade atomically through `inventory.transaction`.

#### Parameters

##### type

`"buy"` \| `"sell"`

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

##### commit

`boolean`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

***

### getBuyPrice()

> **getBuyPrice**(`itemId`, `quantity?`): `number` \| `undefined`

Defined in: [src/shop/ShopBaseModel.ts:363](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L363)

What a customer pays to buy `quantity` units, or `undefined` when the item cannot be
traded here.

#### Parameters

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

`number` \| `undefined`

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getBuyPrice`](../interfaces/Shop.md#getbuyprice)

***

### getEffectiveCatalog()

> **getEffectiveCatalog**(): [`ShopCatalogEntry`](../interfaces/ShopCatalogEntry.md)[]

Defined in: [src/shop/ShopBaseModel.ts:281](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L281)

The effective catalog, resolved now from the current rules and item categories.

#### Returns

[`ShopCatalogEntry`](../interfaces/ShopCatalogEntry.md)[]

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getEffectiveCatalog`](../interfaces/Shop.md#geteffectivecatalog)

***

### getInterest()

> **getInterest**(`itemId`): `number`

Defined in: [src/shop/ShopBaseModel.ts:268](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L268)

The effective commercial percentage of an item: the highest `categoryInterests` value
among its categories, otherwise `interest`.

#### Parameters

##### itemId

`string`

#### Returns

`number`

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getInterest`](../interfaces/Shop.md#getinterest)

***

### getItems()

> **getItems**(`filter?`): [`ShopProduct`](../interfaces/ShopProduct.md)[]

Defined in: [src/shop/ShopBaseModel.ts:331](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L331)

The products of the shop: catalog items that are unlocked and tradable, with stock and
prices. By default only items in stock are listed.

#### Parameters

##### filter?

[`ShopProductFilter`](../interfaces/ShopProductFilter.md)

#### Returns

[`ShopProduct`](../interfaces/ShopProduct.md)[]

#### Example

```ts
// a reusable, game-specific presentation filter
const forPlayerLevel = (product: ShopProduct) =>
    (product.item as MyItem).requiredLevel <= player.level;
shop.getItems({ predicate: forPlayerLevel });
```

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getItems`](../interfaces/Shop.md#getitems)

***

### getMissingItems()

> **getMissingItems**(): `object`[]

Defined in: [src/shop/ShopBaseModel.ts:383](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L383)

The eligible items below their target, with the missing units (bounded by maxStack and
uniqueness). Locked and non-tradable items are left out.

#### Returns

`object`[]

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getMissingItems`](../interfaces/Shop.md#getmissingitems)

***

### getRestockCandidates()

> **getRestockCandidates**(): [`RestockCandidate`](../interfaces/RestockCandidate.md)[]

Defined in: [src/shop/ShopBaseModel.ts:560](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L560)

The items the restock can buy now: missing, with a positive unit cost the shop can afford.
Items whose value rounds to a cost of 0 are never restocked (no free stock).

#### Returns

[`RestockCandidate`](../interfaces/RestockCandidate.md)[]

***

### getSellPrice()

> **getSellPrice**(`itemId`, `quantity?`): `number` \| `undefined`

Defined in: [src/shop/ShopBaseModel.ts:373](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L373)

What a customer receives for selling `quantity` units, or `undefined` when the item cannot
be traded here.

#### Parameters

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

`number` \| `undefined`

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getSellPrice`](../interfaces/Shop.md#getsellprice)

***

### getStoredProperty()

> `protected` **getStoredProperty**\<`T`\>(`propertyName`): `T` \| `undefined`

Defined in: [src/registries/StoredClasses.ts:54](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L54)

Read a persistent property; `undefined` when it was never changed in this game.

#### Type Parameters

##### T

`T`

#### Parameters

##### propertyName

`string`

#### Returns

`T` \| `undefined`

#### Inherited from

[`ShopStoredClass`](ShopStoredClass.md).[`getStoredProperty`](ShopStoredClass.md#getstoredproperty)

***

### getTarget()

> **getTarget**(`itemId`): `number`

Defined in: [src/shop/ShopBaseModel.ts:252](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L252)

The stock target of an item in this shop (0 when not eligible).

#### Parameters

##### itemId

`string`

#### Returns

`number`

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`getTarget`](../interfaces/Shop.md#gettarget)

***

### includeCategory()

> **includeCategory**(`category`): `void`

Defined in: [src/shop/ShopBaseModel.ts:199](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L199)

Add a category to `includedCategories` (and remove it from `excludedCategories`).

#### Parameters

##### category

`string`

#### Returns

`void`

***

### isEligible()

> **isEligible**(`itemId`): `boolean`

Defined in: [src/shop/ShopBaseModel.ts:239](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L239)

Whether an item is in the effective catalog (explicit or included by category, and not
excluded). It does not consider `unlocked`/`tradable`.

#### Parameters

##### itemId

`string`

#### Returns

`boolean`

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`isEligible`](../interfaces/Shop.md#iseligible)

***

### prepareTrade()

> `protected` **prepareTrade**(`type`, `customerId`, `items`): `object`

Defined in: [src/shop/ShopBaseModel.ts:419](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L419)

Validate a trade and compute its total, without changing anything.

#### Parameters

##### type

`"buy"` \| `"sell"`

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

`object`

##### result

> **result**: [`InventoryResult`](../type-aliases/InventoryResult.md)

##### trade?

> `optional` **trade?**: [`ShopTrade`](../interfaces/ShopTrade.md)

***

### resetCategory()

> **resetCategory**(`category`): `void`

Defined in: [src/shop/ShopBaseModel.ts:209](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L209)

Remove a category from both `includedCategories` and `excludedCategories`.

#### Parameters

##### category

`string`

#### Returns

`void`

***

### restock()

> **restock**(`options?`): [`RestockResult`](../type-aliases/RestockResult.md)

Defined in: [src/shop/ShopBaseModel.ts:597](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L597)

Bring the stock toward the catalog targets using the shop's own money: one unit at a time,
at the current `item.value` (rounded up), until every target is met or nothing else can be
afforded. The shop may spend all its money but never goes below zero. The whole restock is
one atomic `inventory.transaction`.

Call it when your game decides (e.g. a new day): there is no automatic schedule. With the
default `Math.random`, restocking again after going back may choose different items; pass a
seeded `random` for deterministic results.

#### Parameters

##### options?

[`RestockOptions`](../interfaces/RestockOptions.md)

#### Returns

[`RestockResult`](../type-aliases/RestockResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`restock`](../interfaces/Shop.md#restock)

***

### selectRestockItem()

> **selectRestockItem**(`candidates`, `random`): [`RestockCandidate`](../interfaces/RestockCandidate.md)

Defined in: [src/shop/ShopBaseModel.ts:576](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L576)

Choose the next item to buy during a restock. By default a weighted random choice that
favors greater relative shortages (`missing / target`). Override it to change the strategy.

#### Parameters

##### candidates

[`RestockCandidate`](../interfaces/RestockCandidate.md)[]

##### random

() => `number`

#### Returns

[`RestockCandidate`](../interfaces/RestockCandidate.md)

***

### sell()

> **sell**(`customerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:542](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L542)

The customer sells units of an item to the shop: money and item move atomically.

#### Parameters

##### customerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`sell`](../interfaces/Shop.md#sell)

***

### sellItems()

> **sellItems**(`customerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Defined in: [src/shop/ShopBaseModel.ts:550](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L550)

The customer sells several items at once: all or nothing.

#### Parameters

##### customerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`sellItems`](../interfaces/Shop.md#sellitems)

***

### setCategoryInterest()

> **setCategoryInterest**(`category`, `interest`): `void`

Defined in: [src/shop/ShopBaseModel.ts:214](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L214)

Set (or remove, with `undefined`) the commercial percentage of a category.

#### Parameters

##### category

`string`

##### interest

`number` \| `undefined`

#### Returns

`void`

***

### setCategoryTarget()

> **setCategoryTarget**(`category`, `target`): `void`

Defined in: [src/shop/ShopBaseModel.ts:221](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L221)

Set (or remove, with `undefined`) the target quantity of a category.

#### Parameters

##### category

`string`

##### target

`number` \| `undefined`

#### Returns

`void`

***

### setStoredProperty()

> `protected` **setStoredProperty**(`propertyName`, `value`): `void`

Defined in: [src/registries/StoredClasses.ts:61](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L61)

Write a persistent property (it must be JSON-serializable). `undefined` restores the
initial value. Validate the value before calling it.

#### Parameters

##### propertyName

`string`

##### value

`unknown`

#### Returns

`void`

#### Inherited from

[`ShopStoredClass`](ShopStoredClass.md).[`setStoredProperty`](ShopStoredClass.md#setstoredproperty)

***

### validateTrade()

> **validateTrade**(`_trade`): [`InventoryResult`](../type-aliases/InventoryResult.md) \| `undefined`

Defined in: [src/shop/ShopBaseModel.ts:414](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/shop/ShopBaseModel.ts#L414)

Optional custom eligibility rule, checked after every built-in rule by preflights and by
committed trades. Override it (e.g. in a shared base class of your shops) to forbid trades
with game-specific rules. Return a failure to reject the trade.

#### Parameters

##### \_trade

[`ShopTrade`](../interfaces/ShopTrade.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md) \| `undefined`

#### Example

```ts
class MyShop extends ShopBaseModel {
    override validateTrade(trade: ShopTrade) {
        if (trade.type === "buy" && Object.keys(trade.items).some((id) => tooHighLevel(id))) {
            return failure("trade_rejected", "Your level is too low.");
        }
    }
}
```

#### Implementation of

[`Shop`](../interfaces/Shop.md).[`validateTrade`](../interfaces/Shop.md#validatetrade)
