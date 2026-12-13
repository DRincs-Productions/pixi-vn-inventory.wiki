[**@drincs/pixi-vn-inventory**](../../index.md)

***

[@drincs/pixi-vn-inventory](../../modules.md) / [vite](../index.md) / vitePluginInventory

# Function: vitePluginInventory()

> **vitePluginInventory**(`options?`): `Plugin`

Defined in: [src/vite/index.ts:108](https://github.com/DRincs-Productions/pixi-vn-inventory/blob/b78f02fe50e3ed74e03b6c92ef7284cfe9040ece/src/vite/index.ts#L108)

Vite plugin for Pixi'VN Inventory. Use it together with `vitePluginPixivn`:

- generates typed item and shop IDs ([VitePluginInventoryOptions.typeFilePath](../interfaces/VitePluginInventoryOptions.md#typefilepath));
- serves read-only game information while the dev server runs:
  `GET /__pixi-vn-inventory/items`, `GET /__pixi-vn-inventory/shops`,
  `GET /__pixi-vn-inventory/info` — definitions, current configured properties, initial
  inventories and effective catalogs (static information, no live stock or balances: use the
  `window.inventory` testing bridge for those);
- enables the `window.inventory` testing bridge in development.

When `vitePluginPixivn` is present it waits for its content to be loaded and regenerates the
IDs after each of its reloads, so a single `content` barrel can register characters, labels,
items and shops.

## Parameters

### options?

[`VitePluginInventoryOptions`](../interfaces/VitePluginInventoryOptions.md)

## Returns

`Plugin`

## Example

```ts
// vite.config.ts
import { vitePluginPixivn } from "@drincs/pixi-vn/vite";
import { vitePluginInventory } from "@drincs/pixi-vn-inventory/vite";

export default defineConfig({
    plugins: [
        vitePluginPixivn({ content: "./src/content/index.ts", typeFilePath: "./src/pixi-vn.keys.gen.ts" }),
        vitePluginInventory({ typeFilePath: "./src/inventory.keys.gen.ts" }),
    ],
});
```
