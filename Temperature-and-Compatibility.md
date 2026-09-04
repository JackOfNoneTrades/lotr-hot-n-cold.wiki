# Temperature and mod compatibility

## Frost and heat immunity

Enable `printMobs` for one launch if you need the exact registered entity names:

```properties
B:printMobs=true
```

Then configure immune mobs:

```properties
S:mobsImmuneToFrost <
    lotr.HighElf
    Sheep
>

S:mobsImmuneToHeat <
    Pig
>
```

Entity names are exact and capitalization matters.

## Hot and frosty biomes

Enable `printBiomes` for one launch if you need biome names and IDs:

```properties
B:printBiomes=true
```

Then list biome names or numeric IDs:

```properties
S:frostBiomes <
    96
    forodwaith
>

S:heatBiomes <
    nearHarad
    gorgoroth
>
```

Turn the two print settings off after collecting the names because they make startup logs much larger.

## EnviroMine biome temperatures

When EnviroMine is installed, Hot N Cold can provide ambient temperatures for LOTR biomes:

```properties
S:enviromineBiomeTemperatures <
    shire:26.5
    forodwaith:0
    nearHarad:36.4
    gorgoroth:41.6
>
```

Each line is `biome:temperatureC`. A numeric biome ID may replace the biome name.

To generate Hot N Cold's full default list, set:

```properties
B:autoPopulateEnviromineBiomeTemperatures=true
```

Delete the existing `enviromineBiomeTemperatures` block and start the game once. Existing values are otherwise left alone. Values deliberately customized in EnviroMine's own `lotr.cfg` take priority.

EnviroMine Continuation is supported. Hot N Cold also warns about biome-ID collisions that can make EnviroMine use the wrong biome temperature.

For Streams, Greg Caves and Wild Caves 3, see [rivers and caves](World-Generation).

## Custom NPCs

When Custom NPCs is installed, Hot N Cold makes LOTR biomes available in its biome-selection interface.

## War of the Ring dedicated servers

The War of the Ring dedicated-server restriction is removed automatically. There is no config switch to enable.

## Optional-mod behavior

- Hot N Cold loads without War of the Ring, Mo' Creatures, IvToolkit, EnviroMine, Custom NPCs, or Bad Mobs.
- WOTR animal cleanup does nothing when War of the Ring is absent.
- EnviroMine settings do nothing when EnviroMine is absent.
- Bad Mobs can remain installed, but duplicate blacklists are best avoided.
