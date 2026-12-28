# Chrome Hearts Horse Shoe Tee Shirt

Custom clothing mod for GTA VI — standalone `.asi` plugin, no Vice Clothes app needed.

## Requirements

- **VISE** `0.9.10` or newer
- **Launcher:** Vodka, Bogdy, or LarpMoreBetter
- **Game build:** `1.0.2.1`
- **Vice Clothes:** Not required

## Installation

1. **Find your launcher's plugins folder:**
   - **Vodka** — `vodka-win64\plugins\`
   - **Bogdy** — `Bogdy\mods\`
   - **LarpMoreBetter** — `LarpMoreBetter\plugins\`

2. **Drop the `.asi` file in** — Copy `Clothes - Chrome Hearts Horse Shoe Tee Shirt.asi` into the plugins folder. That's the only file you need.

3. **Launch the game** — Start the game through your launcher as usual. No configuration needed.

> **Note:** Make sure `vise-textures.asi` and `vise-vfs.asi` are also present in your plugins folder. These ship with VISE and handle texture loading.

## Finding the shirt in game

1. Go to the **Dr. Froogal** thrift store.
2. Head to the **back of the shop**.
3. Look for the **consignment T-shirt rack**, right next to the doorway.
4. Click on the **consignment T-shirts** — the Chrome Hearts Horse Shoe Tee is inside that menu.

**Price:** $879

> All of my T-shirt mods are sold from this same consignment rack, so once you know where it is you'll find every one of them there.

## Uninstall

Delete `Clothes - Chrome Hearts Horse Shoe Tee Shirt.asi` from the plugins folder. That's it — nothing in the base game was modified, and your save is unaffected.

## Troubleshooting

| Problem | Fix |
|---|---|
| Shirt isn't in the consignment menu | Check the `.asi` is directly inside plugins, not in a subfolder, and that the file extension really is `.asi` and not `.asi.txt`. |
| Game crashes on launch | You're likely on VISE older than 0.9.10. Update VISE. |
| Nothing loads at all | Confirm VISE itself is installed correctly and that it's loading other plugins. |
| Still missing after an update | Game updates can reset or wipe the plugins folder — re-add the file. |

## How this mod was made

This plugin was created using **Vice Clothes**, a clothing mod tool for GTA VI. Vice Clothes takes custom texture artwork and compiles it into a standalone `.asi` plugin that registers the clothing item with the game's wardrobe system via VISE natives.

The `source/` folder contains the texture files used to create this mod. The `.asi` file is the compiled output from Vice Clothes — there is no hand-written source code, as the tool generates the plugin automatically from the design files.
