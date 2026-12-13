[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / InventoryErrorCode

# Type Alias: InventoryErrorCode

> **InventoryErrorCode** = `"invalid_id"` \| `"unknown_owner"` \| `"owner_collision"` \| `"same_owner"` \| `"unknown_item"` \| `"unknown_shop"` \| `"duplicate_id"` \| `"invalid_definition"` \| `"invalid_quantity"` \| `"invalid_amount"` \| `"insufficient_quantity"` \| `"insufficient_money"` \| `"max_stack_exceeded"` \| `"unique_violation"` \| `"overflow"` \| `"item_locked"` \| `"item_not_tradable"` \| `"not_in_catalog"` \| `"target_exceeded"` \| `"trade_rejected"` \| `"transaction_aborted"` \| `"async_transaction"` \| `"exception"` \| `"invalid_state"`

Defined in: [src/registries/errors.ts:31](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/registries/errors.ts#L31)

The code of a failed inventory, shop or registration operation.

| Code | Meaning |
| --- | --- |
| `invalid_id` | An ID is not a non-empty string. |
| `unknown_owner` | The owner is neither a registered character nor a registered shop. |
| `owner_collision` | The same ID is registered both as a character and as a shop. |
| `same_owner` | Source and destination of a transfer or trade are the same owner. |
| `unknown_item` | The item is not registered. |
| `unknown_shop` | The shop is not registered. |
| `duplicate_id` | A different definition is already registered with the same ID. |
| `invalid_definition` | A definition (or a change to a mutable property) is not valid. |
| `invalid_quantity` | A quantity is not a non-negative safe integer. |
| `invalid_amount` | An amount of money is not a non-negative safe integer. |
| `insufficient_quantity` | The owner does not have enough units of the item. |
| `insufficient_money` | The owner does not have enough money. |
| `max_stack_exceeded` | The result would exceed the item's `maxStack` in one inventory. |
| `unique_violation` | The result would put more than one unit of a unique item in the game. |
| `overflow` | The result would exceed `Number.MAX_SAFE_INTEGER`. |
| `item_locked` | The item is locked and cannot be traded or restocked. |
| `item_not_tradable` | The item is not tradable. |
| `not_in_catalog` | The item is not in the shop's effective catalog. |
| `target_exceeded` | The shop would hold more than its target quantity. |
| `trade_rejected` | A custom eligibility rule (`validateTrade`) rejected the trade. |
| `transaction_aborted` | An earlier operation of the same transaction already failed. |
| `async_transaction` | A transaction callback returned a promise. |
| `exception` | The transaction callback threw. |
| `invalid_state` | A saved state cannot be restored. |
