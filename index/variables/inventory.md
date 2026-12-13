[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [index](../index.md) / inventory

# Variable: inventory

> `const` **inventory**: `object`

Defined in: [src/inventory/inventory.ts:277](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/inventory/inventory.ts#L277)

The inventory system: money and items of every character and shop, kept in one global state
keyed by owner ID. Owners are registered Pixi'VN characters and registered shops.

- Reads never create state: an owner that never owned anything reads as empty.
- Mutations validate everything first and return an [InventoryResult](../type-aliases/InventoryResult.md): a failure leaves
  the state unchanged.
- Groups of operations can be committed atomically with [inventory.transaction](#transaction).
- The state is saved with the game, rewound when the player goes back and reset on a new game.

Money is an integer amount of one currency. Locked items are hidden from listings, snapshots
and statistics unless `includeLocked` is set; reads by item ID always see them.

## Type Declaration

### addOnChange

> **addOnChange**: (`handler`) => () => `void`

Register a handler called after every committed change, restore and new game, with the
list of changes. It never sees intermediate transaction states.

#### Parameters

##### handler

[`InventoryChangeHandler`](../type-aliases/InventoryChangeHandler.md)

#### Returns

A function that removes the handler.

() => `void`

#### Example

```ts
const remove = inventory.addOnChange(({ reason, changes }) => {
    for (const change of changes) {
        if (change.type === "money") console.log(change.ownerId, change.current);
    }
});
```

### removeOnChange

> **removeOnChange**: (`handler`) => `void`

Remove a handler registered with [inventory.addOnChange](#addonchange).

#### Parameters

##### handler

[`InventoryChangeHandler`](../type-aliases/InventoryChangeHandler.md)

#### Returns

`void`

### restorePolicy

#### Get Signature

> **get** **restorePolicy**(): [`RestorePolicy`](../type-aliases/RestorePolicy.md)

What happens when a restored save breaks the current definitions. See [RestorePolicy](../type-aliases/RestorePolicy.md).

##### Default

```ts
"strict"
```

##### Returns

[`RestorePolicy`](../type-aliases/RestorePolicy.md)

#### Set Signature

> **set** **restorePolicy**(`value`): `void`

##### Parameters

###### value

[`RestorePolicy`](../type-aliases/RestorePolicy.md)

##### Returns

`void`

### addItem()

> **addItem**(`ownerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Add units of an item.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### addItems()

> **addItems**(`ownerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Add several items at once: all or nothing.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### addMoney()

> **addMoney**(`ownerId`, `amount`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Add money (a non-negative integer).

#### Parameters

##### ownerId

`string`

##### amount

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canAddItem()

> **canAddItem**(`ownerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check, without changing anything, whether [inventory.addItem](#additem) would succeed.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canAddItems()

> **canAddItems**(`ownerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check whether [inventory.addItems](#additems) would succeed.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canRemoveItem()

> **canRemoveItem**(`ownerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check whether [inventory.removeItem](#removeitem) would succeed.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canRemoveItems()

> **canRemoveItems**(`ownerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check whether [inventory.removeItems](#removeitems) would succeed.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canTransaction()

> **canTransaction**(`callback`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check, without changing anything, whether [inventory.transaction](#transaction) with the same
callback would succeed. The callback runs against a throwaway copy of the state.

#### Parameters

##### callback

() => `unknown`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canTransferItem()

> **canTransferItem**(`fromId`, `toId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check whether [inventory.transferItem](#transferitem) would succeed.

#### Parameters

##### fromId

`string`

##### toId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### canTransferItems()

> **canTransferItems**(`fromId`, `toId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Check whether [inventory.transferItems](#transferitems) would succeed.

#### Parameters

##### fromId

`string`

##### toId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### clear()

> **clear**(`ownerId`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove all money and items of an owner. A shop is not re-initialized afterwards.

#### Parameters

##### ownerId

`string`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### clearAll()

> **clearAll**(): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove all money and items of every owner, shops included.

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### clearItems()

> **clearItems**(`ownerId`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove every item of an owner (locked ones included). Money is kept.

#### Parameters

##### ownerId

`string`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### clearMoney()

> **clearMoney**(`ownerId`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Set the money of an owner to zero. Items are kept.

#### Parameters

##### ownerId

`string`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### exists()

> **exists**(`ownerId`): `boolean`

Whether the owner has any money or item (hidden items included).

#### Parameters

##### ownerId

`string`

#### Returns

`boolean`

### findOwners()

> **findOwners**(`itemId`, `quantity?`): `string`[]

The owners that have at least `quantity` units of an item.

#### Parameters

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

`string`[]

### get()

> **get**(`ownerId`, `options?`): [`InventorySnapshot`](../interfaces/InventorySnapshot.md)

A detached snapshot of an owner's inventory (locked items hidden unless `includeLocked`).

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

[`InventorySnapshot`](../interfaces/InventorySnapshot.md)

### getAll()

> **getAll**(`options?`): `Record`\<`string`, [`InventorySnapshot`](../interfaces/InventorySnapshot.md)\>

Detached snapshots of every non-empty inventory, by owner ID.

#### Parameters

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`Record`\<`string`, [`InventorySnapshot`](../interfaces/InventorySnapshot.md)\>

### getAvailableCapacity()

> **getAvailableCapacity**(`ownerId`, `itemId`): `number`

How many more units of an item the owner can receive, considering `maxStack` and
uniqueness. `Infinity` when there is no limit; `0` for invalid owners or items.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

#### Returns

`number`

### getDistinctItemCount()

> **getDistinctItemCount**(`ownerId`, `options?`): `number`

The number of different items an owner has.

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`number`

### getItemCount()

> **getItemCount**(`ownerId`, `options?`): `number`

The number of units an owner has (sum of quantities).

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`number`

### getItems()

> **getItems**\<`T`\>(`ownerId`, `filter?`): [`OwnedItem`](../interfaces/OwnedItem.md)\<`T`\>[]

The items of an owner, optionally filtered. Each item appears once, whatever the number of
matching categories.

#### Type Parameters

##### T

`T` *extends* [`Item`](../interfaces/Item.md) = [`Item`](../interfaces/Item.md)

#### Parameters

##### ownerId

`string`

##### filter?

[`InventoryItemFilter`](../interfaces/InventoryItemFilter.md)\<`T`\>

#### Returns

[`OwnedItem`](../interfaces/OwnedItem.md)\<`T`\>[]

#### Example

```ts
inventory.getItems("mc", { categories: ["weapons", "armor"] });
inventory.getItems("mc", { categories: ["weapons", "steel"], categoryMatch: "all" });
inventory.getItems<MyItem>("mc", { tradable: true, predicate: (item) => item.weight < 5 });
```

### getMoney()

> **getMoney**(`ownerId`): `number`

The money of an owner.

#### Parameters

##### ownerId

`string`

#### Returns

`number`

### getNetWorth()

> **getNetWorth**(`ownerId`, `options?`): `number`

Money plus [inventory.getTotalValue](#gettotalvalue).

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`number`

### getOwners()

> **getOwners**(): `string`[]

The IDs of every owner with a non-empty inventory.

#### Returns

`string`[]

### getQuantity()

> **getQuantity**(`ownerId`, `itemId`): `number`

The quantity of an item owned (locked items included).

#### Parameters

##### ownerId

`string`

##### itemId

`string`

#### Returns

`number`

### getTotalMoney()

> **getTotalMoney**(): `number`

The total money in the whole game.

#### Returns

`number`

### getTotalQuantity()

> **getTotalQuantity**(`itemId`): `number`

The total units of an item in the whole game.

#### Parameters

##### itemId

`string`

#### Returns

`number`

### getTotalValue()

> **getTotalValue**(`ownerId`, `options?`): `number`

The current reference value (`item.value`) of everything an owner has.

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`number`

### hasItem()

> **hasItem**(`ownerId`, `itemId`, `quantity?`): `boolean`

Whether the owner has at least `quantity` units of an item.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

`boolean`

### hasItems()

> **hasItems**(`ownerId`, `items`): `boolean`

Whether the owner has at least the given quantity of every item.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

`boolean`

### hasMoney()

> **hasMoney**(`ownerId`, `amount`): `boolean`

Whether the owner has at least `amount` money.

#### Parameters

##### ownerId

`string`

##### amount

`number`

#### Returns

`boolean`

### inTransaction()

> **inTransaction**(): `boolean`

Whether a transaction is running.

#### Returns

`boolean`

### isEmpty()

> **isEmpty**(`ownerId`, `options?`): `boolean`

Whether the owner has no money and no (visible, unless `includeLocked`) item.

#### Parameters

##### ownerId

`string`

##### options?

[`VisibilityOptions`](../interfaces/VisibilityOptions.md)

#### Returns

`boolean`

### removeItem()

> **removeItem**(`ownerId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove units of an item. Fails when the owner has fewer units.

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### removeItems()

> **removeItems**(`ownerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove several items at once: all or nothing.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### removeMoney()

> **removeMoney**(`ownerId`, `amount`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Remove money. Fails when the owner has less; money never goes below zero.

#### Parameters

##### ownerId

`string`

##### amount

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### restockAllShops()

> **restockAllShops**(`options?`): `Record`\<`string`, [`RestockResult`](../type-aliases/RestockResult.md)\>

Restock every registered shop, in registration order, each with its own `restock` method.
A shop that fails (or throws) does not stop the others.

#### Parameters

##### options?

[`RestockOptions`](../interfaces/RestockOptions.md)

#### Returns

`Record`\<`string`, [`RestockResult`](../type-aliases/RestockResult.md)\>

The result of each shop, by shop ID.

### restockShop()

> **restockShop**(`shopId`, `options?`): [`RestockResult`](../type-aliases/RestockResult.md)

Run the restock of a shop (its own, possibly overridden, `restock` method).

#### Parameters

##### shopId

`string`

##### options?

[`RestockOptions`](../interfaces/RestockOptions.md)

#### Returns

[`RestockResult`](../type-aliases/RestockResult.md)

### setMoney()

> **setMoney**(`ownerId`, `amount`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Set the exact money of an owner.

#### Parameters

##### ownerId

`string`

##### amount

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### setQuantities()

> **setQuantities**(`ownerId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Set the exact quantity of several items at once: all or nothing.

#### Parameters

##### ownerId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### setQuantity()

> **setQuantity**(`ownerId`, `itemId`, `quantity`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Set the exact quantity of an item (0 removes it).

#### Parameters

##### ownerId

`string`

##### itemId

`string`

##### quantity

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### transaction()

> **transaction**(`callback`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Run several inventory operations atomically. Inside the callback every operation sees the
staged changes and uses the usual validation. Everything is committed only if every
operation succeeds: a failed operation (even if its result is ignored), a returned failure
or an exception rolls back all the changes. Change events are sent once, after the commit.

- The callback must be synchronous: returning a promise rolls back and fails with
  `async_transaction`.
- A nested `transaction` joins the outer one: they commit or roll back together.
- An exception is re-thrown after the rollback.
- Atomicity covers the inventory state only, not other side effects of the callback.

#### Parameters

##### callback

() => `unknown`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

#### Example

```ts
const result = inventory.transaction(() => {
    inventory.removeItem("mc", "iron", 3);
    inventory.removeItem("mc", "wood", 2);
    inventory.removeMoney("mc", 50);
    inventory.addItem("mc", "sword");
});
if (!result.success) console.warn(result.message);
```

### transferAll()

> **transferAll**(`fromId`, `toId`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Move all money and items of an owner to another one: all or nothing.

#### Parameters

##### fromId

`string`

##### toId

`string`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### transferItem()

> **transferItem**(`fromId`, `toId`, `itemId`, `quantity?`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Move units of an item between owners. Non-tradable and locked items can be transferred.

#### Parameters

##### fromId

`string`

##### toId

`string`

##### itemId

`string`

##### quantity?

`number` = `1`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### transferItems()

> **transferItems**(`fromId`, `toId`, `items`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Move several items between owners at once: all or nothing.

#### Parameters

##### fromId

`string`

##### toId

`string`

##### items

[`ItemQuantities`](../type-aliases/ItemQuantities.md)

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### transferMoney()

> **transferMoney**(`fromId`, `toId`, `amount`): [`InventoryResult`](../type-aliases/InventoryResult.md)

Move money between owners.

#### Parameters

##### fromId

`string`

##### toId

`string`

##### amount

`number`

#### Returns

[`InventoryResult`](../type-aliases/InventoryResult.md)

### validate()

> **validate**(`ownerId`): [`InventoryFailure`](../interfaces/InventoryFailure.md)[]

Check an owner's inventory against the current definitions (unknown owner/items, unique
items owned twice, maxStack exceeded). Nothing is changed or deleted.

#### Parameters

##### ownerId

`string`

#### Returns

[`InventoryFailure`](../interfaces/InventoryFailure.md)[]

The problems found; empty when the inventory is valid.

### validateAll()

> **validateAll**(): [`InventoryFailure`](../interfaces/InventoryFailure.md)[]

Check every inventory and every registered shop. See [inventory.validate](#validate).

#### Returns

[`InventoryFailure`](../interfaces/InventoryFailure.md)[]

## Example

```ts
import { inventory } from "@drincs/pixi-vn-inventory";

inventory.addMoney("mc", 100);
inventory.addItem("mc", "apple", 3);
inventory.transferItem("mc", "alice", "apple");
inventory.getQuantity("mc", "apple"); // 2
```
