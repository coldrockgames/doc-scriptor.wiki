To create a new script, you only need to instantiate the `Scriptor` class:

```js
var _script = new Scriptor(_name, _script_source_code, [_owner]);
```

Each script can be bound to an `owner`  at the time of creation (or rebound later during execution, see below). The owner can be any struct, class, or game object.  Within the script, the owner is accessible as `self.`, meaning the script behaves as if it were "a part of the owner".

Tip: Assign a meaningful name to your script to make it easier to identify where compile-time or runtime errors occur.

By default, a script is **not automatically compiled** when created. However, you can compile it immediately by calling `.compile()` on the constructor. This is a builder function and returns `self`, allowing for create-and-compile in one step:

```js
var _script = new Scriptor(_name, _script_source_code, [_owner]).compile();
```

## Best Practice
It is recommended to bulk-create and compile your scripts during game startup, such as on the initial loading screen.

* **Reason**: Scriptor is optimized for runtime performance, meaning the complex calculations and interpretation occur during the compile step. This requires more resources during compilation but ensures lightning-fast execution later.

* **Implementation**: Compile your scripts during game startup and simply call .run() when needed during gameplay.

## Rebinding the Owner
When you create a game with lots of objects of the same kind, like Bullets or Cards or NPCs, which are all three typical consumers of scripts, you will find it ineffective, to create hundreds of copies of the same script and also compile them hundreds of times.

Scripts run in sync, meaning, in one single frame, as any other function does. Therefore, only one script can run at any time.
So you can freely rebind any script to another owner, by simply specifying it, when you call the `run()` method:

```js
_script.run([_owner]);
```
If the script hasn't been compiled yet, it will be compiled before it starts.

Calling `run()` without any arguments specified will rerun the script on the current owner.\
To run a script under a new _owner_, simply call `run(_owner)` to rebind it on-the-fly.\
If your entire script source code does not contain any access to `self.` (the owner), no rebinding is necessary.

## Running a script without an owner
You may completely ignore the owner of a script, but keep in mind, that you don't have `self.` available then.

Some scripts act globally or do only things that are not bound to one specific object, so this is a valid option, but you must keep in mind, that you can't use `self`.

## Update/Change the Source Code of a Script
There may be situations, where you need to change the source code of an already compiled script (maybe based on situations or actions of the player).

You do not need to create a new Scriptor instance, instead, you may update the code in the existing instance (so your pointers to the script won't break).

```js
_script.update_source_code(_new_source);
```
> [!NOTE]
> This will cause a recompile when you `.run()` the script next time.\
> `update_source_code` is also chainable, so you may as well invoke `.update_source_code(...).compile()` right now.