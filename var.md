The `var` keyword in Scriptor is **optional ** when declaring a script variable.

Using var offers additional safeguards, such as raising an error if the variable has already been declared in the script. This helps improve code safety by preventing accidental overwrites.\
However, it has no performance impact at runtime.

### Definition
```
var <variable_name> = [value|expression|initializer]
```

```js
var myvar = 25    // declaration with a value
var myvar = self.x + self.sprite_width / 2   // declaration with expression
var myvar = []    // Declaration with array initializer
var myvar = {}    // Declaration with struct initializer
```

### Initializers
Assigning values to an array is supported, but not to struct members.

Therefore, this is allowed:
```js
var myarray = [1,2,3,4]
var myarray = ["Hello", "World", self.text]
```

But this is not allowed:
```js
var mystruct = { x:255, y:200 }   // This is an error

// Use this instead
var mystruct = {}
mystruct.x = 255
mystruct.y = 200
```
