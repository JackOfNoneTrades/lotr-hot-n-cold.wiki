# Development and testing

## Build

```sh
./gradlew build
```

The published jar is reobfuscated for a normal Minecraft installation. Do not install a jar whose filename ends in `-dev.jar`.

## LOTR-only dedicated server

```sh
./gradlew runServer -PlotrOnlyRuntime -PrunServerWorkingDirectory=run/lotr-only-server
```

This runs LOTR and Hot N Cold without the optional War of the Ring, Mo' Creatures, IvToolkit, EnviroMine, Custom NPCs, or Bad Mobs integrations.

## Full War of the Ring server fixture

```sh
./gradlew serverFixtureJar
./gradlew runServer
```

Wait for `SERVER_FIXTURE_PASSED` in `run/server/logs/fml-server-latest.log`, then enter `stop` for a clean shutdown.

The fixture checks WOTR animal cleanup, global and regional blocks, every spawn category, the elephant crash guard, command inspection, safe reloads, randomized equipment, targeting priority, empty choices, protected NPCs, and dedicated-server startup.

## Development client

```sh
./gradlew runClient
```

Modern-Java launch variants are also provided by the build. Development-only fixtures are not included in published jars.

Add `-PworldgenCompatRuntime` to a development run to include Streams, Farseek, Greg Caves, Mycelium and Wild Caves 3. They remain optional compile-time dependencies and are not bundled in the published jar.

## Obfuscated production tests

`scripts/test-production.sh` launches genuine Minecraft/Forge release jars using a prepared Fjord test instance. Unlike a development launch, it checks the mappings and loading behavior used by players. Build its separate test fixture with:

```sh
./gradlew --no-configuration-cache build productionFixtureJar
```

See `scripts/README.md` in the main repository for prerequisites and profiles. The `combined` profile checks actual cave decorations and river-water blocks, then NPC spawning, equipment persistence and client synchronization in the same singleplayer session. Do not install the fixture jar in a normal playing instance.

## License

LGPLv3 with the repository's SNEED license addition. See `LICENSE` in the main repository for the exact terms.
