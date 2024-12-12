### Definition
```
do
    // write the code to be repeated here
until [conditional_expression]
```

`do...until` is an _exit-controlled-loop_, this means, the content of the loop is executed _at least once_, as the exit-condition is only evaluated at the end of the loop, in contrast to a `while` or a `for` loop, which check the condition at their beginning.

```js
// A simple form of a repeat x-times loop

i = 0
do
    // do something
    i++
until i == 10
```