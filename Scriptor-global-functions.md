Aside of creating scripts in code through `new Scriptor(...)`, the library offers some global functions to make your life even more easier.

# Loading Scripts From File(s)

## scriptor_from_file
This function loads a script file into memory and registers it with Scriptor.\
The script has _not been compiled_ yet!\
The `Scriptor` instance is returned, so you may very well used it like\
`scriptor_from_file(yourname, yourfile, yourowner).compile();`

```js
/// @func	scriptor_from_file(_name, _filename, _owner = undefined)
/// @desc	Loads a scriptor file synchronously. The returnvalue is the Scriptor instance.
///		NOTE: A sync file access BLOCKS until it is finished, so you better use this only
///		during loading screens!
function scriptor_from_file(_name, _filename, _owner = undefined) {
```

## scriptor_read_script_tree_async
This is one of the power horses of the Scriptor library.\
The function reads an entire file tree of scripts asynchronously in one go into memory and registers them.\
**The scripts will be also compiled when they are loaded!**

The default folder read is the `SCRIPTOR_ROOT_FOLDER` you have set in the `Scriptor_Configuration` file in the `__GAME_SETUP__` folder of the project.

You may set a `_file_task_callback`, which will be invoked for every single file found and it receives the FileAsyncWorker from raptor, so you may add `.on_finished(...)` callbacks to each of those tasks to hook on every loaded file, when it is completed (and compiled).

```js
/// @func	scriptor_read_script_tree_async(_file_task_callback = undefined, _folder = SCRIPTOR_ROOT_FOLDER)
/// @desc	Reads an entire tree of scriptor files (SCRIPTOR_FILE_EXTENSION) recursively.
///		Each script file is loaded and compiled in one go.
///		You receive a struct as return value but keep in mind, that this struct will
///		be filled async across several frames until all files are loaded and compiled,
///		but you may use it to store it in some global variable if you need access to all
///		scripts in one place, if they are not self-registering with the broker.
///		If you use only self-registering scripts, you may as well ignore the return value.
function scriptor_read_script_tree_async(_folder, _file_task_callback = undefined) {
```

# Run an Existing Script