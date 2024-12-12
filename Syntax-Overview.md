The syntax of scriptor is a mixture of gml, BASIC and command shell scripting.

Some of the design decisions, that led to this syntax form have been done for performance reasons, to keep the parser as small and performant as possible, in case you need to recompile at runtime more often.

This led to these _general syntax concepts_.

## General Syntax Concepts

### 1. You write a _script_, not a _program_
A scriptor script runs from top to bottom, like a command shell script. There are no functions, classes or constructors.\
It is executed line by line, from top to bottom.\
Flow control is available through _loops_, _conditional if-statements_ and _goto_ commands.\
To leave early, an _exit_ command is available.

### 2. Every command must be in a single line
This means, no builder pattern, no multi-line statements, no { code blocks } are allowed. Every line of code must be executable on its own.

### 3. "if" requires "then"
The keyword `then`, known from the BASIC language, has been included in the requirements of _if-statements_, to separate the _condition_ block from the _action_ block.

```js
// This is an error
if self.hitpoints == 0 exit

// This is valid
if self.hitpoints == 0 then exit
```

### 4. There is no "else"
Due to the single-line rule#2 above, if-then-else is implemented in the same way, you would do it in a command shell script: with _goto_ and a _jump over_, like shown below.

The same pattern can be used to simulate a multi-line _then_ part, by simply creating a jump label to the end of the block.

```js
if some_var != 0 then goto nonzero
// do the part, when some_var == 0
goto go_ahead

nonzero:
// do the part, when some_var != 0

go_ahead:
// continue your script
```

### 5. No semicolon `;` is required
As each statement runs on its own line, there is no need to finalize a statement with a `;` semicolon.