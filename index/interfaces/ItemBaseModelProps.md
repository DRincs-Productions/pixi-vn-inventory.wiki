[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / ItemBaseModelProps

# Interface: ItemBaseModelProps

Defined in: [src/classes/ItemBaseModel.ts:11](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L11)

The properties of [ItemBaseModel](../classes/ItemBaseModel.md).

## Properties

### categories?

> `optional` **categories?**: `string`[]

Defined in: [src/classes/ItemBaseModel.ts:25](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L25)

Initial category aliases.

#### Default

```ts
[]
```

***

### description?

> `optional` **description?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:27](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L27)

Optional display description.

***

### discardable?

> `optional` **discardable?**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:37](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L37)

Optional hint for your UI. It has no built-in gameplay effect.

#### Default

```ts
true
```

***

### icon?

> `optional` **icon?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:29](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L29)

Optional icon (URL or asset alias).

***

### image?

> `optional` **image?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:31](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L31)

Optional image (URL or asset alias).

***

### maxStack?

> `optional` **maxStack?**: `number`

Defined in: [src/classes/ItemBaseModel.ts:21](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L21)

Maximum quantity in one inventory. Unset means no limit.

***

### name

> **name**: `string`

Defined in: [src/classes/ItemBaseModel.ts:13](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L13)

The display name.

***

### rarity?

> `optional` **rarity?**: `string`

Defined in: [src/classes/ItemBaseModel.ts:33](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L33)

Optional rarity label. It has no built-in gameplay effect.

***

### tradable?

> `optional` **tradable?**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:19](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L19)

#### Default

```ts
true
```

***

### unique?

> `optional` **unique?**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:17](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L17)

#### Default

```ts
false
```

***

### unlocked?

> `optional` **unlocked?**: `boolean`

Defined in: [src/classes/ItemBaseModel.ts:23](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L23)

Initial visibility.

#### Default

```ts
true
```

***

### value

> **value**: `number`

Defined in: [src/classes/ItemBaseModel.ts:15](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L15)

The initial reference value: finite and non-negative.

***

### weight?

> `optional` **weight?**: `number`

Defined in: [src/classes/ItemBaseModel.ts:35](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/classes/ItemBaseModel.ts#L35)

Optional weight. It has no built-in gameplay effect.
