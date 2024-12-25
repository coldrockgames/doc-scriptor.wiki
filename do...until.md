### Definition
```
do
    // write the code to be repeated here
until <condition>[==true]
```

The `do...until` is an _exit-controlled-loop_, meaning the loop body is always executed at least once. The `exit` condition is evaluated at the end of each iteration, unlike `while` or `for` loops, which check the condition before the loop body executes.

```js
// A simple form of a repeat x-times loop

i = 0
do
    // do something
    i++
until i == 10
```