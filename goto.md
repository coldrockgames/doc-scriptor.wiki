Scriptor is organized like a command shell script. As there are no functions, code blocks, constructors or other mechanics available, `goto` is an important command to control the code flow.

### Definition
```
goto <jump_label>
```

A `goto` jumps to a defined [[Jump Label|Jump Labels]] somewhere in your script and continues execution there.

```js
if some_bool == false goto skip_over
// do something if some_bool == true

skip_over:
// Execution continues here
```