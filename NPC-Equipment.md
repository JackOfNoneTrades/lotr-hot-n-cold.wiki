# Customizing NPC equipment

Hot N Cold can randomize the gear of newly spawned LOTR NPCs. By default, this covers natural spawns only. You can also enable LOTR spawn eggs, structures, and invasions. Existing NPCs and NPCs created directly with commands are not changed.

All examples belong inside `.minecraft/config/hotncold.cfg`.

## Include eggs, structures, and invasions

Turn on any sources you want to use. All three switches are off by default:

```properties
B:customizeSpawnEggLOTREquipment=true
B:customizeStructureLOTREquipment=true
B:customizeInvasionLOTREquipment=true
B:customizePersistentLOTREquipment=true
```

The egg option includes LOTR eggs used by a player or a dispenser. The structure option includes newly generated buildings and their NPC respawners. The invasion option covers newly spawned invasion waves.

**The last line matters:** LOTR marks these NPCs as persistent (not meant to despawn). Without it, the existing persistent-NPC protection still skips them. Hired, custom-named, and quest-linked NPCs remain protected unless you explicitly enable their corresponding options below.

Your normal gear rules are reused; no second equipment list is needed. Gear is selected once, after LOTR finishes setting up the NPC. Loading a saved world or reloading the configuration does not re-roll existing gear.

Save the configuration and restart Minecraft, or run `/hotncold equipment reload` while playing. A restart already reads the settings; you do not also need the command. To test an egg, use a new, unnamed LOTR egg for the NPC named in your rule.

## Melee weapons

Each line is `target;item;weight`:

```properties
S:lotrNPCWeaponRules <
    lotr.GondorSoldier;lotr:item.swordGondor;10
    lotr.GondorSoldier;lotr:item.swordRohan;3
    lotr.GondorSoldier;empty;1
>
```

The weights above mean 10 chances for a Gondor sword, 3 for a Rohan sword, and 1 for no melee weapon.

## Ranged weapons and shields

```properties
S:lotrNPCRangedWeaponRules <
    lotr.GondorArcher;lotr:item.ironCrossbow;3
    lotr.GondorArcher;empty;1
>

S:lotrNPCShieldRules <
    faction:GONDOR;ALIGNMENT_GONDOR;10
    faction:GONDOR;empty;1
>
```

Shields use LOTR shield codes such as `ALIGNMENT_GONDOR` and `ALIGNMENT_ROHAN`, not item names.

## Armor

Armor lines are `target;slot;item;weight`. Valid slots are `boots`, `leggings`, `chest`, and `helmet`.

```properties
S:lotrNPCArmorRules <
    lotr.GondorSoldier;helmet;lotr:item.helmetGondor;10
    lotr.GondorSoldier;helmet;lotr:item.helmetRanger;2
    lotr.GondorSoldier;helmet;empty;1
    lotr.GondorSoldier;chest;lotr:item.bodyGondor;10
>
```

Every armor slot rolls independently. Invalid items and armor placed in the wrong slot are rejected with a warning.

## Target several NPC types

Create a group by listing one NPC per line:

```properties
S:lotrNPCGroupMembers <
    guards;lotr.GondorSoldier
    guards;lotr.GondorArcher
    guards;lotr.RohanMan
    archers;lotr.GondorArcher
    archers;lotr.RohirrimArcher
>
```

Then use `group:guards` or `group:archers` as the target in any equipment rule:

```properties
S:lotrNPCWeaponRules <
    group:guards;lotr:item.swordGondor;10
    group:guards;lotr:item.swordRohan;5
    group:guards;empty;1
>
```

Targets can be:

- `lotr.GondorSoldier` for one exact NPC type;
- `group:guards` for a group you define;
- `faction:GONDOR` for an entire LOTR faction;
- `all` as a fallback for every LOTR NPC.

When several targets cover the same gear slot, priority is exact NPC, first matching custom group, faction, then `all`.

## Replace gear or fill empty slots

Replace normal LOTR gear:

```properties
B:replaceExistingLOTREquipment=true
```

Only fill slots LOTR left empty:

```properties
B:replaceExistingLOTREquipment=false
```

This affects only future spawns from enabled sources. If `false`, a soldier who already has a helmet keeps it; set it to `true` to replace that helmet with your chosen one.

## Special NPC protection

These safe defaults preserve player-managed and special NPCs:

```properties
B:customizeHiredLOTREquipment=false
B:customizeNamedLOTREquipment=false
B:customizeQuestLOTREquipment=false
B:customizePersistentLOTREquipment=false
```

Change an option to `true` only if that type of NPC should also receive configured gear.

## Inspect, reload, and log

```text
/hotncold equipment explain lotr.GondorSoldier
/hotncold equipment explain group:guards
/hotncold equipment explain faction:GONDOR
/hotncold equipment explain all
/hotncold equipment reload
```

Reload requires operator permission or cheats and changes only future spawns. Existing NPC gear remains untouched.

For temporary testing, log the final selected gear and protected NPCs that were skipped:

```properties
B:logLOTREquipmentChanges=true
```

Disable this afterward on busy servers to avoid a large log.
