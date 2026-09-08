# Lightning sounds

Minecraft 1.7.10 normally plays two sounds when lightning strikes: thunder and an explosion sound. The explosion sound comes from vanilla Minecraft, not War of the Ring. LOTR also has its own thunder audio; this setting leaves thunder alone.

To mute only lightning's explosion sound, put this inside the `general` section of `.minecraft/config/hotncold.cfg`:

```properties
B:disableLightningExplosionSound=true
```

Restart Minecraft after changing it. On a dedicated server, change the server's configuration and restart the server. The equipment and spawn reload commands do not reload this setting.

- Off by default (`false` keeps normal sound).
- Applies in every dimension, including Middle-earth and the Overworld.
- Keeps thunder and explosion sounds from TNT, creepers, and other ordinary explosions.
- Does not change the lightning flash, damage, fire, or LOTR's separate lightning-grief protection.
- Multiplayer uses the server's setting; changing only your client config cannot mute sounds sent by an unconfigured server.
- Targets the normal Minecraft lightning entity. Mods or spells playing their own separate impact sounds are not globally muted.

When enabled, the startup log contains `Lightning explosion sound disabled`. For a quick test, compare a nearby lightning strike with a normal TNT explosion in a disposable world.
