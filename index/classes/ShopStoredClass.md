[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ShopStoredClass

# Class: ShopStoredClass

Defined in: [src/registries/StoredClasses.ts:48](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L48)

Base class for shop classes that implement mutable properties with their own getters and
setters. See [ItemStoredClass](ItemStoredClass.md).

## Extended by

- [`ShopBaseModel`](ShopBaseModel.md)

## Constructors

### Constructor

> **new ShopStoredClass**(`id`): `ShopStoredClass`

Defined in: [src/registries/StoredClasses.ts:50](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L50)

#### Parameters

##### id

`string`

#### Returns

`ShopStoredClass`

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/registries/StoredClasses.ts:49](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L49)

## Methods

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
