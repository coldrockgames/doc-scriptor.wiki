Creating a module is as simple and straightfoward as creating any script, with two little differences:
* You do not need to compile or run a module.
* Modules do not have an _owner_, as they are passive.

It is a passive piece of code, that can be `#include`d into any other script. Only then it gets compiled and executed. And then, it also receives an _owner_.

To create a module, call `scriptor_add_module(...)` (see [Module Functions](https://github.com/coldrockgames/doc-scriptor/wiki/Module-Functions#managing-your-modules) instead of `new Scriptor(...)`, which you would do, when you create a script.

Example:
```js
scriptor_add_module("roll_dice", @"
    self.dice_result = roll_dice(6)
");
```
This will create a module named "roll_dice" which will roll one 6-sided die.\
The result of the roll is stored in the `dice_result` variable of the owner of the script.

It can now be used like:
```js
#include roll_dice

if self.dice_result == 6 self.combat.opponent.die()
```

