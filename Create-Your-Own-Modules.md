Creating a module is as simple and straightfoward as creating any script, with two little differences:
* You do not need to compile or run a module.
* Modules do not have an _owner_, as they are passive.

It is a passive piece of code, that can be `#include`d into any other script. Only then it gets compiled and executed. And then, it also receives an _owner_.

To create a module, call `scriptor_add_module(...)` instead of `new Scriptor(...)`, which you would do, when you create a script.

