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