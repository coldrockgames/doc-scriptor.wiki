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

Both functions offer an `_arguments` parameter. There are four possible things you can send as _arguments:
|_arguments|in the script as|description|
|---|---|---|
|`undefined`<br/>nothing, skip the parameter|`$args`|If you omit the `_arguments` then `$args` is an empty array|
|`"Hello World"`<br/>(any single value)|`$args`|The length of `$args` is 1, holding the value|
|`[ 1, 2, 3 ]`<br/>(an array)|`$args`|`$args` holds a _copy_ of the array, like `[ 1, 2, 3 ]`.<br/>It is NOT the case, that `$args[0]` holds the array!<br/>Send a 3-member-array and `$args` will have 3 members.|
|`{ foo: "bar" }`<br/>(a struct)|`foo == "bar"`|If you supply a struct, the struct is copied directly<br/>to the script's variables pool.<br/>This way you can even use kind of named arguments,<br/>as each of the struct members is available as variable<br/>in the running script|