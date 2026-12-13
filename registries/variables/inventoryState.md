[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [registries](../index.md) / inventoryState

# Variable: inventoryState

> `const` **inventoryState**: `object`

Defined in: [src/registries/state.ts:47](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/state.ts#L47)

**`Internal`**

The live committed state. Used internally by the inventory system: to change it, use the
`inventory` namespace and the item/shop properties instead.

## Type Declaration

### initializedShops

#### Get Signature

> **get** **initializedShops**(): readonly `string`[]

##### Returns

readonly `string`[]

### owners

#### Get Signature

> **get** **owners**(): `Readonly`\<`Record`\<`string`, [`InventoryEntry`](../../index/interfaces/InventoryEntry.md)\>\>

The committed owners. Never mutate the returned object.

##### Returns

`Readonly`\<`Record`\<`string`, [`InventoryEntry`](../../index/interfaces/InventoryEntry.md)\>\>

### clear()

> **clear**(): `void`

Reset to the beginning of a new game.

#### Returns

`void`

### commit()

> **commit**(`owners`, `initializedShops`): `void`

Replace the committed owners and initialized shops (already validated).

#### Parameters

##### owners

`Record`\<`string`, [`InventoryEntry`](../../index/interfaces/InventoryEntry.md)\>

##### initializedShops

`string`[]

#### Returns

`void`

### export()

> **export**(): [`InventoryGameState`](../../index/interfaces/InventoryGameState.md)

#### Returns

[`InventoryGameState`](../../index/interfaces/InventoryGameState.md)

A detached copy of the whole state, safe to put in a save or a history step.

### getDefinitionProperty()

> **getDefinitionProperty**\<`T`\>(`kind`, `id`, `property`): `T` \| `undefined`

#### Type Parameters

##### T

`T`

#### Parameters

##### kind

`DefinitionKind`

##### id

`string`

##### property

`string`

#### Returns

`T` \| `undefined`

### restore()

> **restore**(`data`): `void`

Replace the whole state with a copy of `data` (already validated).

#### Parameters

##### data

[`InventoryGameState`](../../index/interfaces/InventoryGameState.md)

#### Returns

`void`

### setDefinitionProperty()

> **setDefinitionProperty**(`kind`, `id`, `property`, `value`): `void`

#### Parameters

##### kind

`DefinitionKind`

##### id

`string`

##### property

`string`

##### value

`unknown`

#### Returns

`void`
