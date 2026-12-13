[**@drincs/pixi-vn-inventory**](../index.md)

***

[@drincs/pixi-vn-inventory](../globals.md) / failure

# Function: failure()

> **failure**(`code`, `message`, `details?`): [`InventoryFailure`](../interfaces/InventoryFailure.md)

Defined in: [src/registries/errors.ts:94](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/1fbd82f7f8f8289d8280b131d981c6c0975d112e/src/registries/errors.ts#L94)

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
