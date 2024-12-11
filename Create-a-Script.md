To create a new script, you only need to create an instance of the `Scriptor` class:

```js
var _script = new Scriptor(_owner, _script_source_code);
```

Each script is bound to an `owner`, which can be any struct class or a game object. This owner is available in the script as `self.`, means, the script acts as if it would be "a part of the owner".

By default, a script is not automatically compiled, when created, but you can do so, if you wish, by immediately calling `.compile()` on the constructor. This is a builder function, it returns `self`, so this call is perfectly valid to create-and-compile a script in one go:

```js
var _script = new Scriptor(_owner, _script_source_code).compile();
```

## Best practise
It is recommended, that you bulk-create (and compile) your scripts during game start, on the initial loading screen.

As scriptor is optimized for run-performance to allow the scripts to execute as-fast-as-possible, most of the complex calculation and interpretation work needs to be done during the compile step.

This results in a bigger resource hunger when compiling, for the benefit of a lightning-fast runtime execution of the script.\
Therefore, compile your scripts at game start and just `.run()` them when you need them during your running game.