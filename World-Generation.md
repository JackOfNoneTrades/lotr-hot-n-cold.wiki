# Rivers, caves, and cave decorations

Hot N Cold lets these optional mods generate features in Middle-earth:

| Feature | Mods to install (Minecraft 1.7.10) |
| --- | --- |
| Rivers with a flowing current | Streams and Farseek |
| Greg Caves' cave systems | Greg Caves and Mycelium |
| Stalactites and other cave decorations | Wild Caves 3 |

The production test setup uses Streams 0.3.4, Farseek 2.0.1, Greg Caves 1.3, Mycelium 2.3, and Wild Caves 3 0.4.3.7. These integrations also work alongside War of the Ring and the spawn/equipment settings. You do not need all three world-generation mods to use one of them.

## Turn features on or off

Close Minecraft and edit the existing settings inside `general` in `.minecraft/config/hotncold.cfg`:

```properties
B:enableStreamsMiddleEarth=true
B:enableGregCavesMiddleEarth=true
B:enableWildCavesMiddleEarth=true
```

All three default to `true`. Change one to `false` to disable that integration. A setting has no effect if its required mod is not installed. Disabling Greg Caves compatibility restores LOTR's normal cave generator in Middle-earth.

Restart Minecraft after changing these settings. They affect **new terrain only**: use a new test world or travel into unexplored terrain. They do not rebuild existing chunks. The spawn and equipment reload commands do not reload world generation.

## Choose where Streams rivers can appear

This is the default list:

```properties
S:streamsMiddleEarthBiomes <
    shire
    breeland
    eriador
    rohan
    gondor
    anduinVale
>
```

Add one Middle-earth biome name or numeric biome ID per line. Names ignore capitalization. `printBiomes=true` prints available names and IDs at startup; turn it off again when finished.

An empty list disables Middle-earth rivers. Invalid names are reported in the log. River mouths may connect to ocean, river, and lake biomes even when those connector biomes are not listed. Other parts of a river must fit the allowlist.

An allowed biome is not a guarantee of a river in every chunk. Streams also checks the shape of the terrain and needs a suitable place for the river.

## Wild Caves settings

Hot N Cold adds LOTR stone and ore blocks to Wild Caves' supported underground blocks. Wild Caves' own decoration settings and dimension blacklist still apply. Middle-earth's default dimension ID is `100`; if your Wild Caves blacklist contains that ID, remove it there to allow decorations. Use your pack's actual dimension ID if it differs.

The integration keeps decoration placement below the surface and suppresses Wild Caves' flooded-cave feature in Middle-earth. These safeguards preserve the behavior of the earlier compatibility test build.

## If nothing appears

1. Check the required mods are installed and that you are exploring newly generated Middle-earth terrain.
2. Check Hot N Cold's startup summary for each integration's installed/enabled state.
3. For Streams, check the biome allowlist and any invalid-name warnings. For Wild Caves, check its dimension blacklist and decoration settings.
4. For a short diagnostic run, enable this and restart:

```properties
B:logWorldgenCompatibility=true
```

The log then includes `[worldgen]` entries for cave carving, river processing, and decoration changes. Not every chunk contains a feature. Turn this setting off after testing: it can produce many lines and performs extra block scans. Startup summaries and errors remain visible with diagnostics off.
