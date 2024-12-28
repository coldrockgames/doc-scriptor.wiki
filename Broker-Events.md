A _broker event_ is a compilation of a _data_type_, a _filter_field_, a _filter_value_, a _broadcast_message_ and an _override_ definition. As mentioned earlier, the ScriptorBroker is a broadcast listener, by default listening to `*`, which means: Every broadcast.

So, any broadcast sent in your game (this includes the [raptor-internal broadcasts](https://github.com/Grisgram/gml-raptor/wiki/Raptor-internal-broadcasts)), will be inspected by the broker.\
The broker allows you to attach ("hook") a script to every possible broadcast.

The definition of such a hook has five parts

|Element|Type|Example|Description|
|---|---|---|---|
|Data Type|`string`|`"Enemy"`|The name of a script class or game object.|
|Filter Field|`string`|`"name"`|_Optional._ The name of a field in the sender of the broadcast.<br/>NOTE: Call chains are allowed! Like `data.group.name`.|
|Filter Value|`string`|`"Undead*"`<br/>`"Zombie"`|_Required, if "Filter Field" is present, otherwise optional too._<br/>The value, the field must have, to launch the script. [raptor wildcards](https://github.com/Grisgram/gml-raptor/wiki/Little-Helpers#string_match) are supported.|
|Broadcast|`string`|`"combat.monster.died"`|Must be the exact name of a broadcast message (the `title`). Wildcards are not supported here, as each script must hook to a specific broadcast.|
|Override|`bool`|`true` or `false`|If the event is an _override_, no base class events can trigger. It replaces them.|