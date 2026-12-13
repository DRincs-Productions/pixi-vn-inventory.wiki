[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ItemStoredClass

# Class: ItemStoredClass

Defined in: [src/registries/StoredClasses.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L26)

Base class for item classes that implement mutable properties with their own getters and
setters. Values written with [setStoredProperty](#setstoredproperty) live in the inventory game state, so
they are saved with the game, rewound when the player goes back and reset on a new game.

`ItemBaseModel` extends it; extend `ItemBaseModel` unless you need a completely different
implementation.

## Example

```ts
class Potion extends ItemStoredClass implements Item {
    constructor(readonly id: string, readonly name: string, private readonly baseValue: number) {
        super(id);
    }
    get value(): number {
        return this.getStoredProperty<number>("value") ?? this.baseValue;
    }
    set value(value: number) {
        if (!Number.isFinite(value) || value < 0) throw new Error("invalid value");
        this.setStoredProperty("value", value);
    }
}
```

## Extended by

- [`ItemBaseModel`](ItemBaseModel.md)

## Constructors

### Constructor

> **new ItemStoredClass**(`id`): `ItemStoredClass`

Defined in: [src/registries/StoredClasses.ts:28](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L28)

#### Parameters

##### id

`string`

#### Returns

`ItemStoredClass`

## Properties

### id

> `readonly` **id**: `string`

Defined in: [src/registries/StoredClasses.ts:27](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/StoredClasses.ts#L27)

## Methods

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
