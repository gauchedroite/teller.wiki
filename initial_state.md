## A note about the initial game state

### Setting the initial game state

The "State" value in the GAME INFO is used to set the initial game state. For example, it could be set to ``chapter1``.

### The first situation

The "When" value in a SITUATION is the gating condition for the situation. Only one situation at a time is ever considered. In our example, the situation with ``chapter1`` will be used.

### The first moment

So, which MOMENT in the ``chapter1`` situation is to be played now?

A special state called ``intro`` is created once at the beginning of a game to help fire the very first moment. Gating a moment with ``intro`` will make sure it's the one to play right off the bat.

Since only one moment in a given situation should be gated by "intro", there is no user choice displayed (because there is only one moment available) and the moment is played.

``intro`` is automatically deleted when the moment is over.
