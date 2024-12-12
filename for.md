The `for` loop, is an _Entry-controlled loop_. It's exit condition is checked at the beginning of the loop, so it might never run, if the condition is already false before the first iteration.

### Definition
```
for <variable> = <begin> to <end> [step <increment>]
    // ...
next
```

The syntax of the for loop in scriptor is the same as in the BASIC language. You declare a variable and the range to count it. Optionally you may add a step size (the increment) of each iteration in the loop. This increment may be a negative number to create count-down loops instead of count-up loops.

The default increment is `1`.

The code inside the loop is repeated until the value of the _variable_ is exact or greater (or less than, if counting down) the _end_ value. If the value of the variable is exact the _end_ value, the loop iterates a last time.

In other words, in a `for i = 1 to 10`, the first loop iteration runs with `i = 1` and the last iteration runs with `i = 10`. So both edges are _inclusive_.

A simple count-up loop:
```js
for i = 1 to 10
    // ...
next
```

All three parts of a `for` loop may be expressions, so this is valid:
```js
for i = self.bullets.current to self.bullets.maximum step self.bullets.ammosize
    // ...
next
```

Counting down to zero:
```
for i = 10 to 0 step -1
    // ...
next
```

The [[next]] statement closes the loop code and returns to the beginning of the loop, where the exit condition is evaluated.