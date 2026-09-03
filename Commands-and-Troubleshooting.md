# Commands, logs, and troubleshooting

## Spawn commands

```text
/hotncold spawns dump <biome> [category]
/hotncold spawns explain <biome> <entity>
/hotncold spawns example <biome> <entity> [category]
/hotncold spawns reload
```

Examples:

```text
/hotncold spawns dump shire creature
/hotncold spawns explain shire MoCreatures.Elephant
/hotncold spawns example nearHarad MoCreatures.Lion creature
```

## Equipment commands

```text
/hotncold equipment explain <NPC, group, faction, or all>
/hotncold equipment reload
```

Examples:

```text
/hotncold equipment explain lotr.GondorSoldier
/hotncold equipment explain group:guards
/hotncold equipment explain faction:GONDOR
/hotncold equipment explain all
```

Inspection commands are available without cheats. Reload commands require operator permission or single-player cheats. Use **Open to LAN -> Allow Cheats: ON** when testing in a single-player world.

## Log files

Client and single-player log:

```text
.minecraft/logs/fml-client-latest.log
```

Dedicated-server log:

```text
logs/fml-server-latest.log
```

At server/world startup, look for:

- `LOTR spawn summary`
- `LOTR NPC group summary`
- `LOTR NPC equipment summary`
- `rejected 0 invalid or duplicate choice(s)`

Temporary diagnostic settings:

```properties
B:printMobs=true
B:printBiomes=true
B:logBlockedSpawnAttempts=true
I:blockedSpawnLogIntervalSeconds=60
B:logLOTREquipmentChanges=true
```

Turn `printMobs`, `printBiomes`, and equipment logging off after troubleshooting if the logs become too large.

## Elephant crash

For a crash in `MoCEntityElephant.func_70601_bi`, enable either the broad WOTR cleanup:

```properties
B:removeAllWarOfTheRingAnimalSpawns=true
```

or the elephant-only block:

```properties
S:blockedEntitiesInAllLOTRBiomes <
    MoCreatures.Elephant
>
```

Then restart or run `/hotncold spawns reload`.

## `GC overhead limit exceeded` in Custom Mob Spawner

If the stack trace points to `drzhark.customspawner.configuration.CMSConfiguration.load`, Custom Mob Spawner is exhausting memory while indexing War of the Ring's unusually large entity registry. Hot N Cold does not require Custom Mob Spawner and uses LOTR's native spawning system. Disable Custom Mob Spawner if no other installed mod requires it.

## Enchantment ID conflict with Custom NPCs

If Custom NPCs reports that enchantment IDs 100-103 are already occupied, open `config/CustomNpcs.cfg` and move its starting ID to an unused range, for example:

```properties
EnchantStartId=120
```

## Rules are accepted but nothing changes

- Existing mobs and NPCs are never rewritten; find newly and naturally spawned ones.
- Command and egg spawns intentionally bypass these rules.
- Check exact entity and item capitalization.
- Run the relevant `explain` command.
- Read the startup or reload summary for rejected values.
- For natural spawn tests, use the correct biome and suitable conditions for the selected category.
