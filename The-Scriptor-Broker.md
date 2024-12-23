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

## How Does It Work
Once active, the broker will catch every broadcast you send through the _raptor broadcaster_.

It looks at the `from` field of the broadcast (the _sender_), gets its type, and then checks the list of registered scripts for this type.

If the type is found _and_ a script with a name equal to the `title` of the broadcast exists, this script is now started with a dynamic _rebind_ to the sender of the broadcast as owner of the script. So, if your script uses the `self.` keyword, it will access the sender of the broadcast.

## What About Inheritance?
Good question!

Imagine, you have an object model like this in your game:
