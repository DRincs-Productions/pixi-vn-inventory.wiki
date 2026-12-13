[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / failure

# Function: failure()

> **failure**(`code`, `message`, `details?`): [`InventoryFailure`](../interfaces/InventoryFailure.md)

Defined in: [src/registries/errors.ts:94](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/errors.ts#L94)

Create a failed [InventoryResult](../type-aliases/InventoryResult.md). Use it in custom eligibility rules
(`validateTrade`) to return a meaningful message.

## Parameters

### code

[`InventoryErrorCode`](../type-aliases/InventoryErrorCode.md)

The error code; custom rules usually use `"trade_rejected"`.

### message

`string`

A human-readable description.

### details?

`Record`\<`string`, `unknown`\>

Optional serializable data describing the failure.

## Returns

[`InventoryFailure`](../interfaces/InventoryFailure.md)
