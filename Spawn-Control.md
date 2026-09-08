# Controlling biome spawns

All examples belong inside the `general` section of `.minecraft/config/hotncold.cfg`.

## Remove every War of the Ring animal

```properties
B:removeAllWarOfTheRingAnimalSpawns=true
```

This is the simplest fix for erratic WOTR animal spawning and the Mo' Creatures elephant crash.

## Block one mob everywhere

```properties
S:blockedEntitiesInAllLOTRBiomes <
    MoCreatures.Elephant
>
```

Entity names are exact and capitalization matters.

## Block mobs only in selected biomes

Each line is `entity:biome`:

```properties
S:blockedEntityBiomeRules <
    MoCreatures.Elephant:shire
    MoCreatures.Lion:nearHarad
>
```

Biome capitalization does not matter. A matching War of the Ring replacement biome is handled along with the original LOTR biome.

## Add a natural spawn

Each line is:

```text
entity:biome:category:weight:smallestGroup:largestGroup
```

Example:

```properties
S:addedEntityBiomeRules <
    MoCreatures.Elephant:nearHarad:creature:4:1:2
    MoCreatures.Lion:nearHarad:creature:8:1:3
>
```

- `weight` is relative frequency. A weight of 8 is selected roughly twice as often as a weight of 4 in the same list.
- The last two numbers set the smallest and largest group.
- A blocking rule always wins over an addition.
- Hot N Cold does not add a duplicate when the same mob already exists in that biome and category.

## Spawn categories

- `creature`: ordinary passive land-animal spawning.
- `monster`: hostile-style spawning conditions, usually darkness.
- `waterCreature`: water spawning.
- `ambient`: ambient spawning, normally used by bats.
- `LOTRAmbient`: LOTR's additional ambient list.

The category controls which spawn list selects an entity; it does not change the entity's behavior. For example, a chicken placed in `monster` remains a harmless chicken.

Other mods can add more categories, but not every biome supports them. Hot N Cold safely skips missing lists when blocking or inspecting spawns. An addition to an unsupported category is skipped with a warning naming the biome and category; other valid rules still apply. An empty but supported category can still accept new spawns. `dump` marks unsupported categories, and `example` will not suggest an addition when none of the matching biomes supports it.

## What is preserved

These settings control future natural and LOTR world-generation spawns. They do not remove existing mobs or disable:

- spawn eggs;
- commands;
- breeding;
- mounts;
- unrelated scripted spawns.

The final spawn guard also catches blocked entries added by another mod after startup, before a broken mob-specific spawn check can crash the world.

## Inspect and reload

```text
/hotncold spawns dump shire
/hotncold spawns dump shire creature
/hotncold spawns explain shire MoCreatures.Elephant
/hotncold spawns example shire MoCreatures.Elephant creature
/hotncold spawns reload
```

`dump`, `explain`, and `example` are read-only. `reload` requires operator permission or cheats and safely applies edited spawn settings without restarting.

## Optional blocked-spawn log

```properties
B:logBlockedSpawnAttempts=true
I:blockedSpawnLogIntervalSeconds=60
```

The first blocked attempt is logged immediately. Later attempts are combined into rate-limited summaries so a busy server is not flooded with messages.
