Scriptor operates with _three distinct scopes_, which are essential to understand when writing scripts:

* **Script Scope:** Local data within the running script.
* **Owner Scope:** Data in the object/instance that is bound to the script.
* **Global Scope:** Global variables and functions.

### Script Variable Scope

Script variables are **local ** to the script and are automatically deleted when the script ends. You can declare these variables with or without the `var` keyword.

### Advantages of Using `var`

* Declaring a variable with var raises an error if the variable already exists, preventing accidental overwrites.
* This helps maintain clean and error-free code, especially in complex scripts.

These examples create script variables:
```js
// Declare and assign a variable
var myvar = 15
myvar = 15

// Create a struct with properties
myvar = {}
myvar.innervar  = 23
myvar.innervar2 = 24

// Create an array and modify it
myvar = [0,1,2,3]
array_push(myvar, 4,5,6)
```

## Owner Scope (self)

The owner scope allows you to access, modify, create, and delete variables within the object or instance bound to the script. You can also call the owner's methods.

### How to Use
* Prefix commands with self. to reference the owner.
* All operations are redirected to the owner's variables and methods.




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
