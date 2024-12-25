For professional game projects, you will likely have a large amount of scripts and events, which shall be configurable without modifying the game's source code.

If you have dozens of objects and maybe a hundred different monsters or cards, it can be a very tedious task to register them all one-by-one. For this situation, the ScriptorBroker allows you to bulk-load all definitions through one single json-configuration file.

Here is a short example of the structure of this file, we'll go through it step-by-step after the code.

This is, how the event configuration of the object model shown in [[The Scriptor Broker]] could look like as a json config:
```json
{
    "Monster": {
        "on_combat_start": { "is_override": false, "script_file"  : "monster_combat_start" },
        "on_combat_end":   { "is_override": false, "script_file"  : "monster_combat_end"   },
        "on_attack":       { "is_override": false, "script_file"  : "monster_attack"       },
        "on_hit":          { "is_override": false, "script_file"  : "monster_hit"          },
        "on_die":          { "is_override": false, "script_file"  : "monster_die"          },
    },
    "Lich": {
        "on_life_leech":   { "is_override": false, "script_file"  : "lich_life_leech" },
        "on_hit":          { "is_override": true , "script_file"  : "lich_hit"        },
    },
    "Boss": {
        "on_combat_start": { "is_override": false, "script_file"  : "boss_combat_start" },
        "on_combat_end":   { "is_override": false, "script_file"  : "boss_combat_end"   },
        "on_hit":          { "is_override": true , "script_file"  : "boss_hit"          },
    },
    "UndeadLord": {
        "on_combat_start": { "is_override": true , "script_file"  : "undead_lord_combat_start" },
        "on_hit":          { "is_override": true , "script_file"  : "undead_lord_hit"          },
    },
}
```
The structure is very simple:
* The root level objects are named exactly as your ingame-objects' names. ScriptorBroker hooks on the type name of your objects, this is what it compares, when it catches a broadcast and examines the _sender_ of the broadcast.
* Each of those objects holds a list of "events". These are the names of your broadcasts (the broadcasts' _title_ field) and are also compared by the broker, when it catches a broadcast.
* Each of those event definitions hold a simple structure, containing an `"is_override"` bool value and the name of the `"script_file"` to execute.