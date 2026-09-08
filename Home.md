# Hot N Cold: LOTR Addon

Hot N Cold is a Minecraft 1.7.10 addon for LOTR Legacy. It lets modpack makers control temperature effects, decide what can naturally spawn in LOTR biomes, and randomize the equipment of newly spawned LOTR NPCs.

## Quick solution for the War of the Ring animal problem

Open `.minecraft/config/hotncold.cfg` and enable:

```properties
B:removeAllWarOfTheRingAnimalSpawns=true
```

This removes future natural animal spawns added by War of the Ring. It does not delete existing animals or disable spawn eggs, commands, breeding, mounts, or scripted spawns.

## Guides

- [Installing and updating](Installing-and-Updating)
- [Controlling biome spawns](Spawn-Control)
- [Customizing NPC equipment](NPC-Equipment)
- [Rivers, caves, and cave decorations](World-Generation)
- [Lightning sounds](Sounds-and-Weather)
- [Temperature and mod compatibility](Temperature-and-Compatibility)
- [Commands, logs, and troubleshooting](Commands-and-Troubleshooting)
- [Development and testing](Development-and-Testing)

## Main features

- Remove all War of the Ring animal spawns with one setting.
- Block selected mobs everywhere or only in chosen LOTR biomes.
- Add mobs to LOTR biomes with configurable frequency and group size.
- Give naturally spawned LOTR NPCs randomized weapons, armor, ranged weapons, and shields.
- Target one NPC type, a custom group, a faction, or every LOTR NPC.
- Configure hot and frosty biomes and mob immunity.
- Provide LOTR biome temperatures to EnviroMine.
- Generate Streams rivers, Greg Caves, and Wild Caves decorations in Middle-earth.
- Optionally mute lightning's explosion sound without muting thunder or normal explosions.
- Use LOTR biomes in Custom NPCs.
- Run War of the Ring on a dedicated server.

## Important behavior

Spawn and equipment rules affect future natural or LOTR world-generation spawns. Existing entities are not rewritten. Direct commands, spawn eggs, breeding, mounts, and unrelated scripted spawns are preserved.
