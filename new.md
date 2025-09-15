With this command, you can create instances of struct classes (i.e. call _constructor_ functions).

## Syntax
```js
new("TypeName", <constructor_args>)
```

You see, calling a constructor in scriptor looks more than calling a function named `new` and not a normal constructor. This is due to the language design of scriptor. It handles a constructor call internally equally to a function call.

You supply the _name_ of the class to instantiate as first argument followed by constructor arguments that shall be forwarded to the constructor.

### Examples
* Change the room through a `Transition`
```js
var trans = new("FadeTransition", "rmEntrance", 1, 1)
ROOMCONTROLLER.transit(trans)
```
or shorter as one-liner
```js
ROOMCONTROLLER.transit(new("FadeTransition", "rmEntrance", 1, 1))
```

* Use Utilities, like the Coords
```js
var c2 = new("Coord2")
c2.x = 100
c2.y = 100
```