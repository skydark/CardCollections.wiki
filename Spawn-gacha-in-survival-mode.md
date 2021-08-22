Currently there is no mod item spawn options for survival mode (except the "McMobs Encyclopedia" that can be disabled in config). Suggest to leverage existing customization mods or vanilla loot table to control how to spawn cards / gacha / collection books from dungeon chests / mob drops / fishing / etc.

### Example (by McJty's ["In Control!"](https://www.curseforge.com/minecraft/mc-mods/in-control) mod)

1. Install McJty's ["In Control!"](https://www.curseforge.com/minecraft/mc-mods/in-control) mod
2. Read The [wiki of InControls](https://wiki.mcjty.eu/mods/index.php?title=ControlMods16) if you need (it is a bit long but worth to read since it is very powerful for customization spawns)
3. Or, just follow this example by replacing `.minecraft\config\incontrol\loot.json` (which is automatically generated after running game, the default content should be "[]") with following content:

```json
[
  {
    "mob": "minecraft:zombie",
    "player": true,
    "random": 0.5,
    "item": "card_collections:gacha",
    "nbt": {
      "collection": "mcmobs",
      "m_faction": 1,
      "m_category": 3
    }
  }
]
```

3. Start game, try to kill some zombies! Player will have 50% chance to get a gacha (from "mcmobs" card collection, limited by faction == 1 and category == 3 which are defined in datapack, i.e. cards of overworld hostile mobs) after kill a zombie

The nbt pattern of card, gacha and card collections can be learned by holding an auto-generated creative item in hand and run vanilla command `/data get entity @s SelectedItem`