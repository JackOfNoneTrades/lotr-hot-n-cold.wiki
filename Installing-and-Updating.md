# Installing and updating

## Requirements

- Minecraft 1.7.10
- Minecraft Forge 10.13.4.1614
- LOTR Legacy v36.14
- UniMixins
- Hot N Cold

War of the Ring, Mo' Creatures, IvToolkit, EnviroMine, Custom NPCs, and Bad Mobs are optional. Install the dependencies required by whichever optional mods you use.

Streams/Farseek, Greg Caves/Mycelium, and Wild Caves 3 are also optional. Their Middle-earth integrations are enabled by default when installed. See [rivers and caves](World-Generation) for switches and supported test versions.

Place the mod jars in `.minecraft/mods`, start the game once, and then open:

```text
.minecraft/config/hotncold.cfg
```

All new spawn and equipment lists are empty by default, so installing Hot N Cold alone does not change spawning or NPC equipment.

## Updating an existing installation

1. Back up the world and `config/hotncold.cfg`.
2. Replace only the old Hot N Cold jar.
3. Keep LOTR Legacy and UniMixins installed.
4. Start the game once so Forge adds new settings, then close it before editing the config.

Existing frost, heat, immunity, and EnviroMine settings keep their previous behavior.

The restored world-generation settings use the same names as the earlier `streams-greg-wild-test4` build. Keep your existing choices. Cave and river changes apply only to newly generated terrain and require a Minecraft restart; spawn/equipment reload commands do not reload world-generation settings.

## Replacing Bad Mobs rules

Hot N Cold and Bad Mobs can be installed together. If Bad Mobs was used only to stop War of the Ring animals in LOTR biomes, use one Hot N Cold approach instead:

- `removeAllWarOfTheRingAnimalSpawns=true` removes all WOTR animal additions.
- `blockedEntitiesInAllLOTRBiomes` blocks selected mobs throughout LOTR biomes.
- `blockedEntityBiomeRules` blocks selected mobs only in specified regions.

Avoid maintaining the same blacklist in both mods because it makes troubleshooting harder.

## Safe first settings for NPC equipment

Start in fill-empty mode and keep special NPC protections enabled:

```properties
B:replaceExistingLOTREquipment=false
B:customizeHiredLOTREquipment=false
B:customizeNamedLOTREquipment=false
B:customizeQuestLOTREquipment=false
B:customizePersistentLOTREquipment=false
```

After confirming the rules, change `replaceExistingLOTREquipment` to `true` if configured gear should replace LOTR's normal gear.
