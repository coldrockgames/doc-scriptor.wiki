An assignment statement is one, that sets a value on a _target_.

This can be a variable, like in `var x = 25` or the evaluation of a complex expression like `alive = (enemy.hp > 0 || enemy.immortal)`. In all cases, an assigment statement is defined as one, that has an equals sign `=` as its second word.

While the expression evaluation engine in scriptor is superior, we face some limitations on assignments in favor to parser complexity and performance.

In general, you may assign any value to any variable, this all works fine, like in:
```js
self.x = 100
self.y = 2 * x + self.sprite_xoffset * ROOMCONTROLLER.camera_zoom

myvar = 25

my_array = []
my_array = [1,2,3,4]

my_struct = {}
my_struct.my_val = 25
```

Everything _to the right_ of the equals sign is part of the expression evaluation engine and can have any complexity you want, however, on the _left side_ of the equals sign (the receiving part) of an assignment statement, there are some limitations for array assignments.

You may **not**:
```js
my_array[4] = 25            // this does not work in favor of performance,
array_set(my_array, 4, 25)  // use this instead
```

The most important gml functions for arrays are available out-of-the-box in scriptor:
```
array_pop
array_push
array_shift
array_get
array_set
array_first
array_last
array_length
```