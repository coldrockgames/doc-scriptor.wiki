Scriptor offers some built-in variables. Their name starts with a `$` dollar character. This might look familiar to you, if you know the php language.

There are three $variables, each of them has a specific meaning and scope, when they are available.

# $args
There are two ways, how a scriptor script gets executed:
* _Explicitly_ by invoking the `scriptor_run(...)` global function or by calling `yourscript.run(...)` when you hold a script reference in a variable.
* _Implicitly_ through events, like a [[Self-Registering Script|Self-Registering Scripts]] through the broker or when you register a script as callback for an event or state through the [#script-command in RichJson](https://github.com/coldrockgames/doc-rich-json/wiki/%23script).

## Explicit execution
Let's look at the signatures of the two ways to execute a script explicitly through a gml call:

The global `scriptor_run` function
```js
function scriptor_run(_name, _owner = undefined, _arguments = undefined) {
```

The `.run` method of a script when you have a reference to it in a variable:
```js
run = function(_new_owner = undefined, _arguments = undefined)
```