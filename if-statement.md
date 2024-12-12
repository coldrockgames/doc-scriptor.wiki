### Definition
```
if <condition>[== true] then <action>
```

The _if statement_ allows you to make a _decision_ in your code. You _must_ define an _action_ to be performed, if the _condition_ resolves to `true`.

```js
// Check for some value and leave, if you are done
if self.enemy.count == 0 then exit

// check a bool. "short" syntax (omit "==true" or "==false" is allowed!)
if self.enemy.has_shield then goto shielded
// or
if !self.enemy.has_shield then goto no_shield

```