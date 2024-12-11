To create a new script, you only need to create an instance of the `Scriptor` class:

```js
var _script = new Scriptor(_owner, _name, _script_source_code);
```

Each script is bound to an `owner`, which can be any struct class or a game object. This owner is available in the script as `self.`, means, the script acts as if it would be "a part of the owner".

Give your script a meaningful name, so you get a clear indication in which script a (compile- or runtime-)error occurred.

By default, a script is not automatically compiled, when created, but you can do so, if you wish, by immediately calling `.compile()` on the constructor. This is a builder function, it returns `self`, so this call is perfectly valid to create-and-compile a script in one go:

```js
var _script = new Scriptor(_owner, _name, _script_source_code).compile();
```

## Best Practice
It is recommended, that you bulk-create (and compile) your scripts during game start, on the initial loading screen.

As scriptor is optimized for run-performance to allow the scripts to execute as-fast-as-possible, most of the complex calculation and interpretation work needs to be done during the compile step.

This results in a bigger resource hunger when compiling, for the benefit of a lightning-fast runtime execution of the script.\
Therefore, compile your scripts at game start and just `.run()` them when you need them during your running game.

## Rebinding the Owner
When you create a game with lots of objects of the same kind, like Bullets or Cards or NPCs, which are all three typical consumers of scripts, you will find it ineffective, to create hundreds of copies of the same script and also compile them hundreds of times.

Scripts run in sync, meaning, in one single frame, as any other function does. Therefore, only one script can run at any time.
So you can freely rebind any script to another owner, by simply specifying it, when you call the `run()` method:

```js
_script.run([_owner], [_recompile]);
```
Calling `run()` without any arguments specified will rerun the script on the current owner without recompile.
You may, however, rebind the script to a new owner here, as well as forcing a recompile of the script.

### When is this necessary?
Always, when you rebind the script to another _type_ of owner, or when you modified the source code of the script. To understand this, a little explanation of the compile-process is necessary:

When you compile a script, your source code gets parsed and split into _words_, but this is not the same as simply splitting by blank characters. A word is a term, that in itself, makes sense.\
Here are some examples:
```js
var pos=self.get_position() // Split into "var", "pos", "=", "self.get_position", "(", ")"
pos.x*=2                    // Split into "pos.x", "*=", "2"
```
As you can see, _call chains_, i.e. terms that contain a dot-notation are kept as one word. This is needed to follow the path of a call chain.
During compile, scriptor follows the path (in this case, in the owner, as it is a `self.` statement), to make sure, the function or variable really exists on that instance.

Now when you rebind to another _type_, it might not have this method available and then the script would crash.

If your entire script source code does not contain any access to `self.` (the owner), no rebinding is necessary.