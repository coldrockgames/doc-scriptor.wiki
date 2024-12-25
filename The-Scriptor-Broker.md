## Integration (Almost) Without Code
The `ScriptorBroker` is a [broadcast receiver](https://github.com/Grisgram/gml-raptor/wiki/Broadcasting) that listens to `"*"` (all broadcasts).
Whenever a broadcast is sent, the broker intercepts it, examines the details (e.g., sender, name), and executes the corresponding script if registered.

To create a broker, instantiate the `ScriptorBroker` class and store the instance in your game controller, room controller, or any other appropriate location:

```js
broker = new ScriptorBroker([filter]);
```
* If you want the broker to listen to all broadcasts, use the default `"*"` filter.
* To limit the broadcasts the broker listens to, supply a specific filter when creating the instance.
## Start and Stop the Broker

Activate or deactivate the broker as needed using `start()` and `stop()`.
```js
// Start listening for broadcasts
broker.start();

// Stop listening
broker.stop();
```

## Fully Transparent Operation

Once started, the broker operates transparently and autonomously. It catches broadcasts and executes the associated scripts without requiring further interaction. This design allows for _almost_ codeless integration into your game!

## Note: Singleton Behavior
The `ScriptorBroker` is a _singleton_ class! If you create multiple instances, the most recent one will replace the previous instance.
> [!IMPORTANT]
> Keep in mind, that creating a new instance of the broker will **drop all registered scripts on all types**, equivalent to calling the `clear()` method on the broker!

## How Does It Work
### 1. Broadcast Interception
When active, the broker captures every broadcast sent via the [raptor broadcaster](https://github.com/Grisgram/gml-raptor/wiki/Broadcasting). 

### 2. Sender and Script Matching
It inspects the `from` field of the broadcast (the _sender_), retrieves its type, and checks if a script is registered for that type.  
See [[Registering Broker Events]].

### 3. Script Execution
If the type is found _and_ a script with a name equal to the `title` of the broadcast exists, the broker executes the script, dynamically rebinding the sender as the owner (`self.`) of the script.
* Scripts using the `self.` keyword will refer to the broadcast sender.

## What About Inheritance?
Good question!

Imagine, you have an object model like this in your game (the `+` attributes represent broadcasts with attached scripts):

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
If your game enters combat against the _UndeadLord_, and the player lands a hit, there are two possible outcomes:
* **Single Event Execution**: Only the `on_hit` of the _UndeadLord_ triggers
* **Chained Event Execution**: The `on_hit` events trigger in sequence from Monster -> Boss -> UndeadLord

### Overriding Base Event Definitions
It's your choice!\
You can control how events propagate by using the `is_override` marker:
* **With `is_override `**: The chain is broken, and only the current level’s event executes.
* **Without `is_override`**: The entire chain of events triggers, following the inheritance hierarchy.

More on this in [[Registering Broker Events]] and the [[Scriptor Broker File Format]].

So, you can have it both, whatever fits better in your game.\
You are in control, what will run, just by designing your events in the way you want them to trigger.

## Create Less Objects
Taking the inheritance and the fact, that Scriptor is a _language_ into account, you will likely come to the point, that you need _less objects_ in your game code!

You will probably end up with generic objects only (e.g. only one 'Monster' and maybe one 'Boss' object in your game), because you can create different types of objects with scripts outside your game code. Which means that you can set the sprites, the animations, the audio and everything that has to do with a monster in your scripts too!

This keeps your game code small and at the same time offers you many new advantages.