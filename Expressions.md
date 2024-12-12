Expressions are the heart of scriptor, of every language. The ability, to evaluate any combination of values together with logical operators like _And, Or, Xor_ and _Not_, as boolean expression, which always returns a `true` or `false` value, is the core functionality to allow your code to _make decisions_.

Scriptor contains a precedence engine and supports all common expressions, including braces, to be evaluated.

## Precedence Rules
These are the precedence rules in scriptor, common to most current programming languages, in ascending order:

|Rule|Description|
|---|---|
|`(` and `)`|The lowest precedence, means, every expression _inside_ brackets is evaluated,<br/>before the result of the bracket is known|
|`* /` over `+ -`|Multiplication and Division score higher than Addition and Subtraction|
|`\|\|` over `&&`|`a && b \|\| c` is the same as `a && (b \|\| c)` and not `(a && b) \|\| c`|
