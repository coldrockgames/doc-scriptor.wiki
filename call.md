With this command, you can call another script by its name.

## Syntax
```js
call "<script_name>"
```
Where _script_name_ can be any expression, so you may dynamically build the name of the script to call, like:
```js
call "monster_attacks_" + self.data.race
```

If you have placed your scripts in a folder structure inside your `scripts/` folder, this structure is reflected in a scripts' name, when you want to call it. 

Imagine this folder structure:
```
scripts
    ├───monsters
    │       attack_close.scriptor
    │       attack_ranged.scriptor
    ├───npcs
    │       <...some more files...>
    └───player
    │       <...some more files...>
```
To call the "attack_close" script, you would simply use the full path name, with a slash `/` as path separator:
```js
call "monsters/attack_close"
```

## Variables Are Shared
The `call` command is way more powerful than you might think at first glance, because you also _share variables between the scripts_.

As scriptor, by design, does not offer _functions_ or _methods_, you can work around this limitation with the `call` command, as the invoked script will see the parent scripts' variables while it runs.

This example explains, what happens, if you `call` another script.

```js
// The called script (the "child")
// Just set a variable for demonstration
name = "Hello, I am the child"
```
```js
// The executing script (the "parent")
ilog(name)   // Will print nothing, as name does not exist
call child
ilog(name)   // Will print "Hello, I am the child" now as the child has set it
```

Used right, you can satisfy both requirements of "functions" in a programming language:
* **Pass in parameters/arguments to a function.**\
By simply setting your variables before you `call` the child script.
* **Receive return values from a function.**\
By simply accessing your variables after you have `call`ed the child script.

Let's repeat the example from above, but now with bidirectional variable usage:
```js
// The called script (the "child")
// Just set a variable for demonstration
name = "Hello " + monster_name + ", I am the child"
```
```js
// The executing script (the "parent")
monster_name = "Orc Warrior"  // Set a script variable before calling the child
call child
ilog(name)   // Will print "Hello Orc Warrior, I am the child" now as the child had also access to "monster_name"
```
