[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [registries](../index.md) / shopMutableSpecs

# Function: shopMutableSpecs()

> **shopMutableSpecs**(`id`): `object`

Defined in: [src/registries/RegisteredShops.ts:26](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/RegisteredShops.ts#L26)

**`Internal`**

## Parameters

### id

`string`

## Returns

`object`

### categoryInterests

> **categoryInterests**: `object`

#### categoryInterests.fallback

> **fallback**: `Record`\<`string`, `number`\>

#### categoryInterests.output

> **output**: (`value`) => `Readonly`\<`Record`\<`string`, `number`\>\>

##### Parameters

###### value

`unknown`

##### Returns

`Readonly`\<`Record`\<`string`, `number`\>\>

#### categoryInterests.validate

> **validate**: (`value`) => `Record`\<`string`, `number`\>

##### Parameters

###### value

`unknown`

##### Returns

`Record`\<`string`, `number`\>

### categoryTargets

> **categoryTargets**: `object`

#### categoryTargets.fallback

> **fallback**: `Record`\<`string`, `number`\>

#### categoryTargets.output

> **output**: (`value`) => `Readonly`\<`Record`\<`string`, `number`\>\>

##### Parameters

###### value

`unknown`

##### Returns

`Readonly`\<`Record`\<`string`, `number`\>\>

#### categoryTargets.validate

> **validate**: (`value`) => `Record`\<`string`, `number`\>

##### Parameters

###### value

`unknown`

##### Returns

`Record`\<`string`, `number`\>

### excludedCategories

> **excludedCategories**: `object`

#### excludedCategories.fallback

> **fallback**: `string`[]

#### excludedCategories.output

> **output**: (`value`) => readonly `string`[]

##### Parameters

###### value

`unknown`

##### Returns

readonly `string`[]

#### excludedCategories.validate

> **validate**: (`value`) => `string`[]

##### Parameters

###### value

`unknown`

##### Returns

`string`[]

### includedCategories

> **includedCategories**: `object`

#### includedCategories.fallback

> **fallback**: `string`[]

#### includedCategories.output

> **output**: (`value`) => readonly `string`[]

##### Parameters

###### value

`unknown`

##### Returns

readonly `string`[]

#### includedCategories.validate

> **validate**: (`value`) => `string`[]

##### Parameters

###### value

`unknown`

##### Returns

`string`[]

### interest

> **interest**: `object`

#### interest.fallback

> **fallback**: `number` = `DEFAULT_SHOP_INTEREST`

#### interest.validate

> **validate**: (`value`) => `number`

##### Parameters

###### value

`unknown`

##### Returns

`number`
