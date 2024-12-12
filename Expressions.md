Expressions are the heart of scriptor, of every language. The ability, to evaluate any combination of values together with logical operators like _And, Or, Xor_ and _Not_, as boolean expression, which always returns a `true` or `false` value, is the core functionality to allow your code to _make decisions_.

Scriptor contains a precedence engine and supports all common expressions, including brackets, to be evaluated.

## Precedence Rules
These are the precedence rules in scriptor, common to most current programming languages, in descending order.

Expressions are evaluated in this order:

|Rule|Description|
|---|---|
|`++ --`|Increment/Decrement assigned first|
|`<< >>`|Bit shift over short assign|
|`+= -= *= /= %=`|Short assigns over comparison|
|`== <= >= < >`|Comparison|
|`& \| ^ !`|Logical assignments (^ = Xor)|
|`**` over `*/%+-`|Power is calculated before `*/%+-`|
|`* / %` over `+ -`|Multiplication and Division score higher than Addition and Subtraction (% = modulo)|
|`\|\|` over `&&`|`a && b \|\| c` is the same as `a && (b \|\| c)` and not `(a && b) \|\| c`|
|`(` and `)`|The lowest precedence, means, every expression _inside_ brackets is evaluated,<br/>before the result of the bracket is known|

As you can see in the table above, expression evaluation is by far the most complex topic of a language parser and the language design itself.

> [!NOTE]
> _Long story short:_ `Scriptor` should be able to evaluate any combination of the rules above in any complexity. This is the point, that is mastered by scriptor.
