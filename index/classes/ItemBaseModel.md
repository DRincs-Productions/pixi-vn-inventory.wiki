[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ItemBaseModel

# Class: ItemBaseModel

Defined in: [src/classes/ItemBaseModel.ts:64](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L64)

The default extensible implementation of [Item](../interfaces/Item.md). `value`, `unlocked` and `categories` are
persistent: their changes are validated, saved with the game, rewound when the player goes back
and reset on a new game.

Extend it to add your own properties (they are not persisted automatically: use
`getStoredProperty`/`setStoredProperty` for mutable ones).

## Example

```ts
import { ItemBaseModel, RegisteredItems } from "@drincs/pixi-vn-inventory";

const apple = new ItemBaseModel("apple", { name: "Apple", value: 10, categories: ["food"] });
const sword = new ItemBaseModel("sword", {
    name: "Sword",
    value: 120,
    unique: true,
    categories: ["weapons", "steel"],
});
RegisteredItems.add([apple, sword]);

sword.unlocked = false; // hidden from listings, cannot be traded
sword.addCategory("legendary");
```

## Extends

- [`ItemStoredClass`](ItemStoredClass.md)

## Implements

- [`Item`](../interfaces/Item.md)

## Constructors

### Constructor

> **new ItemBaseModel**(`id`, `props`): `ItemBaseModel`

Defined in: [src/classes/ItemBaseModel.ts:69](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L69)

#### Parameters

##### id

`string`

The unique, stable identifier of the item.

##### props

[`ItemBaseModelProps`](../interfaces/ItemBaseModelProps.md)

The properties of the item.

#### Returns

`ItemBaseModel`

#### Overrides

[`ItemStoredClass`](ItemStoredClass.md).[`constructor`](ItemStoredClass.md#constructor)

## Properties

### defaultCategories

> `readonly` **defaultCategories**: readonly `string`[]

Defined in: [src/classes/ItemBaseModel.ts:134](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L134)

The categories the item has at the start of a new game.

***

### defaultUnlocked

> `readonly` **defaultUnlocked**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:116](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L116)

The visibility the item has at the start of a new game.

***

### defaultValue

> `readonly` **defaultValue**: `number`

Defined in: [src/classes/ItemBaseModel.ts:100](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L100)

The value the item has at the start of a new game.

***

### description?

> `readonly` `optional` **description?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:92](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L92)

***

### discardable

> `readonly` **discardable**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:97](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L97)

***

### icon?

> `readonly` `optional` **icon?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:93](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L93)

***

### id

> `readonly` **id**: `string`

Defined in: [src/registries/StoredClasses.ts:27](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L27)

The stable identifier, used everywhere to refer to the item.

#### Implementation of

[`Item`](../interfaces/Item.md).[`id`](../interfaces/Item.md#id)

#### Inherited from

[`ItemStoredClass`](ItemStoredClass.md).[`id`](ItemStoredClass.md#id)

***

### image?

> `readonly` `optional` **image?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:94](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L94)

***

### maxStack

> `readonly` **maxStack**: `number` \| `undefined`

Defined in: [src/classes/ItemBaseModel.ts:91](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L91)

The maximum total quantity of this item in **one** inventory. Unset means no limit.

#### Implementation of

[`Item`](../interfaces/Item.md).[`maxStack`](../interfaces/Item.md#maxstack)

***

### name

> `readonly` **name**: `string`

Defined in: [src/classes/ItemBaseModel.ts:88](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L88)

The display name.

#### Implementation of

[`Item`](../interfaces/Item.md).[`name`](../interfaces/Item.md#name)

***

### rarity?

> `readonly` `optional` **rarity?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:95](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L95)

***

### tradable

> `readonly` **tradable**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:90](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L90)

When `false` the item cannot be bought, sold or restocked by shops. Ordinary transfers are
still allowed.

#### Default

```ts
true
```

#### Implementation of

[`Item`](../interfaces/Item.md).[`tradable`](../interfaces/Item.md#tradable)

***

### unique

> `readonly` **unique**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:89](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L89)

At most one unit can exist in the whole game (characters and shops included).

#### Default

```ts
false
```

#### Implementation of

[`Item`](../interfaces/Item.md).[`unique`](../interfaces/Item.md#unique)

***

### weight?

> `readonly` `optional` **weight?**: `number`

Defined in: [src/classes/ItemBaseModel.ts:96](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L96)

## Accessors

### categories

#### Get Signature

> **get** **categories**(): readonly `string`[]

Defined in: [src/classes/ItemBaseModel.ts:140](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L140)

The category aliases (read-only array). Assign a new array, or use [addCategory](#addcategory) and
[removeCategory](#removecategory), to change them. Setting `undefined` restores
[defaultCategories](#defaultcategories).

##### Returns

readonly `string`[]

#### Set Signature

> **set** **categories**(`value`): `void`

Defined in: [src/classes/ItemBaseModel.ts:143](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L143)

Category aliases (tags) of the item, such as `["weapons", "steel"]`. Assign a new array to
change them: the returned array is read-only.

##### Default

```ts
[]
```

##### Parameters

###### value

readonly `string`[] \| `undefined`

##### Returns

`void`

Category aliases (tags) of the item, such as `["weapons", "steel"]`. Assign a new array to
change them: the returned array is read-only.

#### Default

```ts
[]
```

#### Implementation of

[`Item`](../interfaces/Item.md).[`categories`](../interfaces/Item.md#categories)

***

### unlocked

#### Get Signature

> **get** **unlocked**(): `boolean`

Defined in: [src/classes/ItemBaseModel.ts:121](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L121)

Whether the item is visible in ordinary listings and can be traded. Setting `undefined`
restores [defaultUnlocked](#defaultunlocked).

##### Returns

`boolean`

#### Set Signature

> **set** **unlocked**(`value`): `void`

Defined in: [src/classes/ItemBaseModel.ts:124](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L124)

When `false` the item is hidden from ordinary listings and cannot be traded or restocked.
Owned units are kept.

##### Default

```ts
true
```

##### Parameters

###### value

`boolean` \| `undefined`

##### Returns

`void`

When `false` the item is hidden from ordinary listings and cannot be traded or restocked.
Owned units are kept.

#### Default

```ts
true
```

#### Implementation of

[`Item`](../interfaces/Item.md).[`unlocked`](../interfaces/Item.md#unlocked)

***

### value

#### Get Signature

> **get** **value**(): `number`

Defined in: [src/classes/ItemBaseModel.ts:105](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L105)

The current reference value. Setting `undefined` restores [defaultValue](#defaultvalue).

##### Throws

When the value is not finite and non-negative.

##### Returns

`number`

#### Set Signature

> **set** **value**(`value`): `void`

Defined in: [src/classes/ItemBaseModel.ts:108](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L108)

The reference economic value: finite and non-negative. It is not a shop price.

##### Parameters

###### value

`number` \| `undefined`

##### Returns

`void`

The reference economic value: finite and non-negative. It is not a shop price.

#### Implementation of

[`Item`](../interfaces/Item.md).[`value`](../interfaces/Item.md#value)

## Methods

### addCategory()

> **addCategory**(...`categories`): `void`

Defined in: [src/classes/ItemBaseModel.ts:152](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L152)

Add one or more category aliases (duplicates are ignored).

#### Parameters

##### categories

...`string`[]

#### Returns

`void`

***

### getStoredProperty()

> `protected` **getStoredProperty**\<`T`\>(`propertyName`): `T` \| `undefined`

Defined in: [src/registries/StoredClasses.ts:32](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L32)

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

[`ItemStoredClass`](ItemStoredClass.md).[`getStoredProperty`](ItemStoredClass.md#getstoredproperty)

***

### hasCategory()

> **hasCategory**(`category`): `boolean`

Defined in: [src/classes/ItemBaseModel.ts:160](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L160)

Check whether the item has a category alias.

#### Parameters

##### category

`string`

#### Returns

`boolean`

***

### removeCategory()

> **removeCategory**(...`categories`): `void`

Defined in: [src/classes/ItemBaseModel.ts:156](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L156)

Remove one or more category aliases.

#### Parameters

##### categories

...`string`[]

#### Returns

`void`

***

### setStoredProperty()

> `protected` **setStoredProperty**(`propertyName`, `value`): `void`

Defined in: [src/registries/StoredClasses.ts:39](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L39)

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

[`ItemStoredClass`](ItemStoredClass.md).[`setStoredProperty`](ItemStoredClass.md#setstoredproperty)
