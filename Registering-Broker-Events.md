In addition to the `start()` and `stop()` methods mentioned in [[The Scriptor Broker]], there are three ways available to connect your in-game broadcasts to the scripts you want to launch.

Each of those ways allows you to set all five components of a [[Broker Event|Broker Events]].

> [!NOTE]
> Remember: The `filter_field` and `filter_value` are optional!\
> But if you supply a `filter_field`, the `filter_value` is also required. They are a pair. Both, or none.\
> To omit them, simply set the arguments to `undefined` when calling any of the functions below.

## 1. Register Scripts Manually
These functions operate on a per-script basis, meaning you must call them for each individual event registration.

### register_script
```js
/// @desc	Register a new script for a type and a broadcast.
///		The type is the object type or script class name,
///		NOT a living instance!
///		The source_code is the script code.
///		If your game holds the scripts in files, use
///		register_file_async(...)
/// @returns	boolean, whether the script was successfully compiled or not
static register_script = function(_type, _filter_field, _filter_value, _is_override, _broadcast, _source_code) {
```

### register_file_async
```js
/// @desc	Register a .scriptor file for a specific type and broadcast
///		NOTE: The file will be loaded async and this function supports
///		the builder pattern and it returns the async handle!
///		To catch the point, when the file is loaded, do something like this:
///		broker.register_file_async(mytype, undefined, undefined, "mybroadcast", "myevent.scriptor")
///		.on_finished(function(result) {
///			// Do what you want to do
///		});
static register_file_async = function(_type, _filter_field, _filter_value, _is_override, _broadcast, _filename) {
```
The file will be loaded async and the function supports the builder pattern and returns the async handle.
To catch the point, when the file is loaded, do something like this:
```js
broker.register_file_async(mytype, undefined, undefined, "mybroadcast", "myevent.scriptor")
.on_finished(function(result) {
    // Do what you want to do
});
```

## 2. Register All Events at Once Using a Configuration File
In a bigger game project, this will be your preferred way. Following the [[Scriptor Broker File Format]], you may send the entire configuration to the broker in one step by calling
```js
/// @desc	Configure multiple events and scripts through a configuration file
///		in .json format, which holds all event definitions in one place.
broker.load_configuration_async(_filename);
```

This function reads a configuration file asynchronously and also supports the builder pattern, so you can catch the completion of the loading process in the same way, as shown above at _register_file_async_.

## 3. Write Self-Registering Scripts
If your game grows so big, that you feel, a global configuration file is not enough (because it grows too big, too many events), you have the option to let your scripts register themselves with the broker upon compile.

If you use this method, you can omit any configuration file, and you don't even need to call `load_configuration_async`.

Instead, you register your entire file tree of scripts from your _included files_ with the global function `scriptor_read_script_tree_async` and you use the `#broker` preprocessor directive in your scripts to register them with the broker.

The command looks like this:
```js
// Unfiltered event, means, "no filter_field and no filter_value"
// #broker <sender> <broadcast> [override]
#broker	Monster "monster.combat.attack.start" override

// Filtered event
// #broker <sender>.<filter_field>: <filter_value> <broadcast> [override]
#broker	Monster.name: "Rogue*" "monster.combat.attack.start" override

#include raptor
#include raptor_logger

ilog("monster is starting its attack...")
```

You may add as many `#broker` lines in your script as you wish, because a script may be triggered by multiple events.

Using this approach has pros and cons.\
**Pro:** No gigantic config file, no loops of registering single files, it all happens "automatically", which is great.\
**Con:** If your game is big (I mean _hundreds of scripts_), and you want to rename a broadcast, you might have to edit _hundreds_ of files with the new broadcast name instead of a simple search & replace in the central config file.

It's up to you, which of these methods is the best for your game. Each game is different and so are their requirements.

## Best Practices: 
* For Small Projects: Use `register_script` or `register_file_async` for simple setups or during development.
* For Large Projects: Prefer using a configuration file to manage events and scripts in a centralized and scalable way or enter the path of self-registering.

