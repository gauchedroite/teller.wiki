# State

## Remember

```
.r gold = 42
.r is-sick
.r john.key = door42
.r john.room = attic
```

Create or assign a state variable some value.
The assignement symbol is either `=` or `:`

Values can be strings, numbers or booleans. 
If a variable is not explicitly set, its default value is `true`.

## Delayed Remember

```
.r surprise/3
.r bang/5 = This is amazing
```

State variables with a forward slash (`/`) in their name will be set at a later time.
In the game time ticks when the user makes a choice, moving the story forward.

The number after the slash is decremented on every tick and removed when the number reaches zero.
It then keeps its value until explicitly deleted.
```
surprise/3
surprise/2
surprise/1
surprise
surprise
```

Any of the transient intermediate state variable can be tested too.
The following condition is thus valid:
```
surprise/1
```
It's value will be true only once, one tick before `surprise` is set for good.

## Delete

```
.x crowbar, gold
.x john.*
.x *
```

Delete one or more state variable.

When the wildcard star `*` is used, all matching state variables are deleted.
The statement `.x *` will only delete state variables not having a period in their name, like `crowbar`, but won't touch two part names like `john.key`.
These have to be deleted with `.x john.*`.

## Flags

```
.f can-repeat
.f must-leave-scene
```

This command is for setting state variables that have special meaning to the game engine.

At this time, the two flags above are the only ones that exist.
