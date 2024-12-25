To address some of the single-line limitations in Scriptor, the `goto` command provides a valid way to navigate and control code flow, similar to command shell scripts.

## Using `goto` and Jump Labels
The `goto` command requires a target, which is defined using _jump labels_.

### What is a Jump Label?
A jump label is any word (without spaces) followed by a colon `:`

Here is an example:
```js
if self.enemy.hp > 0 goto skip_over
self.enemy.set_state("die")

skip_over:   <-- this is the jump label
// continue with the script
```