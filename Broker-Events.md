A **broker event** is defined as a combination of the following elements:
* `data_type`
* `filter_field`
* `filter_value`
* `broadcast_message`
* `override`

As previously mentioned, the ScriptorBroker is a broadcast listener that, by default, listens to * (all broadcasts). This means every broadcast sent in your game, including [raptor-internal broadcasts](https://github.com/Grisgram/gml-raptor/wiki/Raptor-internal-broadcasts), will be inspected by the broker.

The broker allows you to attach ("hook") scripts to any broadcast by defining a set of rules.


So, any broadcast sent in your game (this includes the [raptor-internal broadcasts](https://github.com/Grisgram/gml-raptor/wiki/Raptor-internal-broadcasts)), will be inspected by the broker.\
The broker allows you to attach ("hook") a script to every possible broadcast.

The definition of such a hook has five parts

|Element|Type|Example|Description|
|---|---|---|---|
|Data Type|`string`|`"Enemy"`|The name of a script class or game object. This is the _sender_ (the `.from`) of the broadcast message.|
|Filter Field|`string`|`"name"`|_Optional._ The name of a field in the sender of the broadcast.<br/>NOTE: Call chains are allowed! Like `data.group.name`.|
|Filter Value|`string`|`"Rogue*"`<br/>`"Zombie"`|_Required, if "Filter Field" is present, otherwise optional too._<br/>The value, the field must have, to launch the script. [raptor wildcards](https://github.com/Grisgram/gml-raptor/wiki/Little-Helpers#string_match) are supported.|
|Broadcast|`string`|`"combat.monster.died"`|Must be the exact name of a broadcast message (the `.title`). Wildcards are not supported here, as each script must hook to a specific broadcast.|
|Override|`bool`|`true` or `false`|If the event is an _override_, no base class events can trigger. It replaces them.|

A few examples, in human language, how these parts can be used:

* "Run a script on a broadcast `combat.monster.died` of an `Enemy` object, whose `name` is like `Rogue*`"\
If `Enemy` is one of the base objects in your game, this will catch not only Enemy broadcasts, but also broadcasts of any child class of `Enemy` you may have designed in your game, like Humans, Orcs, Dragons, Undead,... and so on, but it will run _only_, if the `name` of the monster starts with `"Rogue"`.

Now imagine, you have hooked a script to every enemy death like shown above, but you want your _Boss Monsters_ to die in a different way, maybe with a camera flight exclusive to each boss, or a specific sound effect.

You can now add another hook like this:
* "Run a script on a broadcast `combat.monster.died` of a `Boss` object, without any additional filter (run on all bosses)"\
If you do it like that, an _additional_ script will run after the `Enemy` script, if the died monster was a `Boss`.

But it's also possible, that you want:
* "Run a script on a broadcast `combat.monster.died` of a `Boss` object, without any additional filter (run on all bosses) **and ignore other scripts when a boss died**"\
To achieve this, you can add the same hook, but set `override = true` this time, then it will replace/ignore the `Enemy` script, if a boss dies.

---
Read on the next page, how to [[Register Broker Events|Registering Broker Events]].
