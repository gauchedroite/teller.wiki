## Moving to a new situation

The only way to move out of a situation and into a new one is, of course, by changing the game state.

For example, let's say whe are in an ending moment of the ``chapter1`` situation (the situation gated by ``chapter1`` that is) and we need to go to the ``chapter2`` situation. In that case, the state change would be:

```
.x chapter1
.r chapter2, intro
```

So here ``chapter1`` is deleted and ``chapter2`` and ``intro`` are created. 

The state change is nothing but automatic. You get full control over what state you delete and what you create. The only exception is ``intro``, which gets automatically deleted after any moment is played.
