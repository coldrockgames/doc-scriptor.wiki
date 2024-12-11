To overcome some of the single line limitations, `goto` is a valid way of navigating and controlling code flow in scriptor, as it is in command shell scripts.

The `goto` command requires a target, and these targets are set by using _jump labels_.

A jump label is any word (without spaces) that ends with a colon `:`

Here is an example:
```js
if self.enemy.hp > 0 goto skip_over
self.enemy.set_state("die")

skip_over:   <-- this is the jump label
// continue with the script
```