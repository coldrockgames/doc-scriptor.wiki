The `result` command is your way to return a value to the caller of the script.

> [!CAUTION]
> This command **does NOT end the script!**\
> It just sets a return value, but continues afterwards.

## Syntax
```js
result <expression>
```

You can return anything, just like you return anything with a GML "return" statement.

> [!NOTE]
> The result of a preceding run is reset, when the `.run()` method of a scriptor is invoked.\
> You can access the result of the last run through `scriptor.get_result()` but only as long as this scriptor has not been started again.
