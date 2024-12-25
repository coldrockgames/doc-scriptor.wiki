Scriptor operates with _three distinct scopes_, which are essential to understand when writing scripts:

* **_Script_ scope:** Local data within the running script.
* **_Owner_ scope:** Data in the object/instance that is bound to the script.
* **_Global_ scope:** Global variables and functions.

It is important to understand the scopes, when writing a script.

### Script Variable Scope
You can do this with or without the keyword `var`. A script variable exists only inside the script and is automatically deleted when the script ends.

Using `var` has the advantage of raising an error, if the variable is already declared. This can save you from accidental reusing a variable name in the script and overwriting data.

These examples create script variables:
```js
var myvar = 15
myvar = 15

myvar = {}
myvar.innervar  = 23
myvar.innervar2 = 24

myvar = [0,1,2,3]
array_push(myvar, 4,5,6)
```

### Owner Scope (self)
You can read, write, even create and delete variables on the owner of the script and you can call its methods.

To do this, prefix your command with `self.`. Everything is redirected to the owner then.

```js
// If the owner is a game object, this will move the object by 100 pixels in x
self.x += 100
// Call a method on the owner
self.some_method(1,2,3)
// Create a new variable in the owner
self.new_var = 42
```

### global scope
This is treated identically to what you are used to from gml.

Just prefix your command with `global.` to access, read, write and create global variables in the game.

```js
global.some_var = 100

if !global.game_running exit
```
