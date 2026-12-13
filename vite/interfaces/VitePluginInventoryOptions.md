[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [vite](../index.md) / VitePluginInventoryOptions

# Interface: VitePluginInventoryOptions

Defined in: [src/vite/index.ts:51](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L51)

Options for [vitePluginInventory](../functions/vitePluginInventory.md).

## Properties

### items?

> `optional` **items?**: `string` \| `string`[]

Defined in: [src/vite/index.ts:57](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L57)

Glob / path of module(s) whose side effects register items with `RegisteredItems.add`.
Not needed when the same files are already loaded by `vitePluginPixivn`'s `content`.

#### Example

```ts
"./src/content/items.ts"
```

***

### shops?

> `optional` **shops?**: `string` \| `string`[]

Defined in: [src/vite/index.ts:62](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L62)

Glob / path of module(s) whose side effects register shops with `RegisteredShops.add`.

#### Example

```ts
"./src/content/shops.ts"
```

***

### testing?

> `optional` **testing?**: `boolean` \| \{ `windowKey?`: `string`; \}

Defined in: [src/vite/index.ts:77](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L77)

Enable the `window.inventory` testing bridge (`testing.enable()`) on every page load while
the dev server runs. Never injected in `vite build`.

#### Default

```ts
true
```

***

### typeFilePath?

> `optional` **typeFilePath?**: `string`

Defined in: [src/vite/index.ts:71](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L71)

Path (absolute or relative to Vite `root`) of the generated TypeScript file. It exports
`inventoryItemIds` / `inventoryShopIds` (`as const` arrays, e.g. for
`createInventoryHandler`), `inventoryItemIdsEnum` / `inventoryShopIdsEnum`, and augments
`InventoryItemIds` / `InventoryShopIds` so that `ItemId` and `ShopId` become unions of the
known IDs. It is regenerated when content changes and never triggers HMR.

#### Example

```ts
"./src/inventory.keys.gen.ts"
```
