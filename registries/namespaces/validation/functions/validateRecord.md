[**@drincs/pixi-vn-inventory**](../../../../index.md)

***

[@drincs/pixi-vn-inventory](../../../../modules.md) / [registries](../../../index.md) / [validation](../index.md) / validateRecord

# Function: validateRecord()

> **validateRecord**\<`T`\>(`value`, `property`, `id`, `check`): `Record`\<`string`, `T`\>

Defined in: [src/registries/validation.ts:84](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/validation.ts#L84)

A record of non-empty keys to values validated by `check`. Returns a fresh copy.

## Type Parameters

### T

`T`

## Parameters

### value

`unknown`

### property

`string`

### id

`string`

### check

(`entry`, `key`) => `T`

## Returns

`Record`\<`string`, `T`\>
