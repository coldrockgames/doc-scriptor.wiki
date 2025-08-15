Scriptor operates with _three distinct scopes_, which are essential to understand when writing scripts:

* **Script Scope:** Local data within the running script.
* **Owner Scope:** Data in the object/instance that is bound to the script.
* **Global Scope:** Global variables and functions.

## Script Variable Scope

Script variables are *local* to the script. You can declare these variables with or without the `var` keyword.

### Advantages of Using `var`

* Declaring a variable with `var` raises an error if the variable already exists, preventing accidental overwrites.
* This helps maintain clean and error-free code, especially in complex scripts.
* `var`-Variables are automatically deleted when the script ends.

For more information, see the details about the [[var]] command.

For Example:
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

## Owner Scope (`self`)

The owner scope allows you to access, modify, create, and delete variables within the object or instance bound to the script. You can also call the owner's methods.

### How to Use
* Prefix commands with `self.` to reference the owner.
* All operations are redirected to the owner's variables and methods.




```js
// If the owner is a game object, this will move the object by 100 pixels in x
self.x += 100

// Call a method on the owner
self.some_method(1,2,3)

// Create a new variable in the owner
self.new_var = 42
```

## Global Scope (`global`)

The global scope behaves as it does in GML, providing access to global variables and functions.

### How to Use
* Prefix commands with `global.` to read, write, or create global variables.


```js
// Set a global variable
global.some_var = 100

// Use a global variable in a conditional statement
if !global.game_running exit
```
