# Keerdm's Zombie Apocalypse Essentials (KZAE)

Unofficial port of **[Keerdm Zombie Apocalypse Essentials](https://www.curseforge.com/minecraft/mc-mods/keerdm-zombie-apocalypse-essentials)** to **1.21.1 (NeoForge)**.

This mod is a datapack-as-mod that adds zombie apocalypse content via Lost Cities structure generation and loot tables with guns from TACZ.

## Requirements

- [Lost Cities](https://www.curseforge.com/minecraft/mc-mods/the-lost-cities) 1.21-8.3.10+
- [Immersive Weathering renewed](https://modrinth.com/mod/immersive-weather-renewed) (1.21.1 port) 1.0.4+
- [[UNOFFICIAL] TaCZ NeoForge Port](https://www.curseforge.com/minecraft/mc-mods/tacz-1-21-1) 1.1.8+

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
