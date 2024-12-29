### Definition
```
exit <expression>
```

The `exit` command is a simple way to terminate a script. It functions similarly to the `return` statement in other programming languages.

If you add an expression to the `exit` statement, this becomes the return value of the script.\
You can access the return value in GML through `scriptor.get_result()`.

You can return anything, just like you can return anything with a GML "return" statement.

> [!NOTE]
> The result of a preceding run is reset, when the `.run()` method of a scriptor is invoked.\
> You can access the result of the last run through `scriptor.get_result()` but only as long as this scriptor has not been started again.
