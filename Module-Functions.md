Modules operate outside of scripts, they are globally available, once added.

## What is a Module?
In short terms, a module _is any script or part of a script, you like_.

Including a module in your script works identically to the `event_inherited()` function of gml. It is not really a _function call_, instead, the source code of the base event will be copied at the position, where `event_inherited()` resides.

This is a big advantage in gml, as deeper inheritance structures do not cost performance due to long constructor-chains, that need to be called and resolved. No matter, how deep you inherit, your event code is always only one function, without any nested calls.

The `#include` statemend works exactly in the same way, so you may put any single line of code or a full animation sequence into a module. When you write `#include your_module`, the code of this module will be placed exactly at this position. This happens at compile time, not at runtime, so rebinding and recompile work seemlessly.

## Managing Your Modules
To work with modules, there is no class needed to be instantiated, you can manage the modules through a group of _global functions_.

```js
/// @func scriptor_add_module(_name, _source_code)
/// @desc If a module with the specified name already exists, it is overwritten
function scriptor_add_module(_name, _source_code) {
```

```js
/// @func scriptor_remove_module(_name)
/// @desc Delete a module. If the specified module does not exist, this is silently ignored
function scriptor_remove_module(_name) {
```

```js
/// @func scriptor_module_exists(_name)
/// @desc Query existance of a module. Returns bool.
function scriptor_module_exists(_name) {
```
