## Integration (Almost) Without Code
The `ScriptorBroker` is a [broadcast receiver](https://github.com/Grisgram/gml-raptor/wiki/Broadcasting) listening to `"*"` (all broadcasts).
Whenever a broadcast is sent, it catches it and looks into the details (sender, name,...).

If a script is registered for the sender's type and broadcast name, the script will be launched.

To create it, you simply construct an instance and keep it (in your game controller, room controller, wherever you want).

In case, you want a different broadcast filter than `"*"` in your game, you may supply it with the constructor.
```js
broker = new ScriptorBroker([filter]);
```
That's it!

To set it to active listeining state, invoke `start()` and to stop it from listening, invoke `stop()`.
```js
// Start listening for broadcasts
broker.start();

// Stop listening
broker.stop();
```

### 100% transparent
After starting your broker, it is fully transparent. You don't have to interact with it in any way, it works autonomous, catches broadcasts and executes your scripts. That's why it is an _almost_ codeless integration into your game!

> [!NOTE]
> The `ScriptorBroker` is a _singleton_ class! If you create multiple instances, they will replace each other, as there is no reason to have multiple listeners in place for this task.\
> But keep in mind, that creating a new instance of the broker will **drop all registered scripts on all types**, it's the same as if you'd call the `clear()` method on the broker!

## How Does It Work
Once active, the broker will catch every broadcast you send through the _raptor broadcaster_.

It looks at the `from` field of the broadcast (the _sender_), gets its type, and then checks the list of registered scripts for this type.

If the type is found _and_ a script with a name equal to the `title` of the broadcast exists, this script is now started with a dynamic _rebind_ to the sender of the broadcast as owner of the script. So, if your script uses the `self.` keyword, it will access the sender of the broadcast.

## Registering Scripts and Events to the Broker
You have two options to initialize/connect your ingame-broadcasts to the scripts, you want to launch:

**1. Register them manually**

**2. Register them all-at-once through a config file**\
In a bigger game project, this will be your preferred way. Following the [[Scriptor Broker File Format]], you may send the entire configuration to the broker by calling
```js
/// @func	configure_from(_filename)
/// @desc	Configure multiple events and scripts through a configuration file
///			in .json format, which holds all event definitions in one place.
broker.configure_from_async(_filename);
```

This function reads a configuration file asynchronously and return the _async worker_, so you may catch the moment, when the file is loaded by doing something like this:
```js
broker.configure_from_async(_filename)
.on_finished(function(file_contents) {
    // Do whatever you want to do
});
```

## What About Inheritance?
Good question!

Imagine, you have an object model like this in your game (the `+` Attributes are broadcasts with a script attached):

```mermaid
---
title: Monsters
---
classDiagram
    Monster --|> Normal
    Monster --|> Elite
    Monster --|> Boss

    Normal --|> Orc
    Normal --|> Undead

    Elite --|> Orc Captain
    Elite --|> Lich

    Boss  --|> UndeadLord

    Monster: +on_combat_start
    Monster: +on_combat_end
    Monster: +on_attack
    Monster: +on_hit
    Monster: +on_die

    Lich: +on_life_leech
    Lich: +on_hit

    Boss: +on_combat_start
    Boss: +on_combat_end
    Boss: +on_hit

    UndeadLord: +on_combat_start
    UndeadLord: +on_hit

```

You can see, that events occur in multiple places, like the `on_hit`, which triggers for a _Monster_, a _Lich_, a _Boss_ and for the _UndeadLord_.

### Inheritance Matters!
If your game now enters combat versus the _UndeadLord_, and the player hits the boss, there are two things, that can happen now:
* Either, only the `on_hit` of the _UndeadLord_ triggers,
* Or, the entire chain triggers the `on_hit`, from Monster -> Boss -> UndeadLord (in this order)

It's your choice!\
You may mark an event as `override`, which will break the chain and only execute from this level, or you do _not_ set override, then the entire chain triggers.
More on this in [[Scriptor Broker Event]].

So, you can have it both, whatever fits better in your game.\
You are in control, what will run, just by designing your events in the way you want them to trigger.

## Create Less Objects
Taking the inheritance and the fact, that Scriptor is a _language_ into account, you will likely come to the point, that you need _less objects_ in your game code!

You will likely end up with generic objects only (like just a `Monster` and maybe a `Boss` object in your game), because you can create scripts for everything outside of your game code. So you can set the sprite, the animations, the audio, everything related to a monster in your scripts too!

This keeps your game code small. Scripting your game has many advantages.