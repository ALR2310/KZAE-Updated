# Keerdm's Zombie Apocalypse Essentials (KZAE)

Port of **Keerdm Zombie Apocalypse Essentials (TACZ) 1.42** from Minecraft 1.18.2 (Forge) to **Minecraft 1.21.1 (NeoForge)**.

This mod is a datapack-as-mod that adds zombie apocalypse content via Lost Cities structure generation and loot tables with guns from TACZ.

## Requirements

- Minecraft 1.21.1 NeoForge
- [Lost Cities](https://www.curseforge.com/minecraft/mc-mods/the-lost-cities) 1.21-8.3.10+
- [Immersive Weathering](https://www.curseforge.com/minecraft/mc-mods/immersive-weathering) (1.21.1 port) 1.0.4+
- [Timeless & Classics Guns Zero (TACZ)](https://www.curseforge.com/minecraft/mc-mods/timeless-and-classics-zero) 1.1.8+

## Installation

Drop `KZAE-1.21.1.jar` into your `mods/` folder alongside the required mods above.

## Migration Notes (1.18.2 → 1.21.1)

- `META-INF/mods.toml` renamed to `META-INF/neoforge.mods.toml`
- All loot table `"type": "item"` updated to `"type": "minecraft:item"`
- All `set_nbt` functions replaced with `minecraft:set_components` using `minecraft:custom_data` (TACZ guns/ammo) or `minecraft:potion_contents` (potions)
- Vanilla item damage and dye color migrated from NBT to `minecraft:damage` / `minecraft:dyed_color` components
- Enchanted books migrated to `minecraft:stored_enchantments` component

## Notes

Loot tables referencing **Vic's Point Blank** (`pointblank:`) are retained but will produce no loot — Vic's Modern Warfare has no 1.21.1 port at this time. Removing those entries is safe if the mod is not installed.
