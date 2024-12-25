## Overview

For professional game projects with numerous scripts and events, managing configurations directly in the game source code can become tedious and error-prone. The **ScriptorBroker** simplifies this process by allowing you to **bulk-load** definitions through a single JSON configuration file.

## Example Configuration File
Here’s an example of how the configuration for the object model in [[The Scriptor Broker]] could look as a json file:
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

## Where Shall I Place My Script Files?
Similar to other `raptor` modules, the _scriptor_ language has its' own configuration file, which can be found in the `__GAME_SETUP__` section of the _raptor project template_.

### The Scriptor_Configuration File
Scriptor only needs a few configuration keys to work.

The default configuration file looks like this:
```c
/*
    Configuration values for the Scriptor language
*/

// The file extension for scriptor scripts
#macro         SCRIPTOR_EXTENSION		".scriptor"
#macro release:SCRIPTOR_EXTENSION		".scx"

// A sub folder in your working_directory (included files)
// where all scriptor files are stored.
// Set it to "" if you store your scriptor files in included 
// files root.
#macro	SCRIPTOR_ROOT_FOLDER			"scripts/"
```

In most games, you don't need to modify these settings and they are quite self-explanatory.

The default folder for your script files is `scripts` and is placed at the root level of your _included files_ in GameMaker. You may change this value to anything you want, but make sure, the string ends with a `/` slash character.

If you want to place your scripts directly in the root folder of your _included files_ (what I _do NOT recommend!_), you may set this to an empty string `""`.

You can also see, that the file extension changes in the _release_ configuration. With `raptor-pro`, you also acquired a license to the `raptor-json-compiler`, which will encrypt your script files' source code in release configuration, so nobody can tinker with them in your game when published.