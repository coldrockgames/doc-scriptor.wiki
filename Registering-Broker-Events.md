Aside of the `start()` and `stop()` methods mentioned in [[The Scriptor Broker]], you have these methods available to manage your event registrations.

### register_script
```js
/// @func	register_script(_type, _broadcast, _source_code)
/// @desc	Register a new script for a type and a broadcast.
///		The type is the object type or script class name,
///		NOT a living instance!
///		The source_code is the script code.
///		If your game holds the scripts in files, use
///		register_file_async(...)
/// @returns	boolean, whether the script was successfully compiled or not
static register_script = function(_type, _broadcast, _source_code) {
```

### register_file_async
```js
/// @func	register_file_async(_type, _broadcast, _filename)
/// @desc	Register a .scriptor file for a specific type and broadcast
///		NOTE: The file will be loaded async and this function supports
///		the builder pattern and it returns the async handle!
///		To catch the point, when the file is loaded, do something like this:
///		broker.register_file_async(mytype, "mybroadcast", "myevent.scriptor")
///		.on_finished(function(result) {
///			// Do what you want to do
///		});
static register_file_async = function(_type, _broadcast, _filename) {
```

## Registering Scripts and Events to the Broker
You have two options to initialize/connect your ingame-broadcasts to the scripts, you want to launch:

**1. Register them manually**

**2. Register them all-at-once through a config file**\
In a bigger game project, this will be your preferred way. Following the [[Scriptor Broker File Format]], you may send the entire configuration to the broker by calling
```js
/// @func	configure_from(_filename)
/// @desc	Configure multiple events and scripts through a configuration file
///			in .json format, which holds all event definitions in one place.
broker.configure_from_async(_filename);
```

This function reads a configuration file asynchronously and return the _async worker_, so you may catch the moment, when the file is loaded by doing something like this:
```js
broker.configure_from_async(_filename)
.on_finished(function(file_contents) {
    // Do whatever you want to do
});
```
