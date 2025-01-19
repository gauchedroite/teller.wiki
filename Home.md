Welcome to the teller wiki!

Teller is a **game engine** and a **live editor** with a debugging environment for browser based text adventure games.

## The game engine
The game loop plays out by showing *Moments* - which are text chunks of narrative text, display instructions and game state mutation operations - and then letting the player choose the next Moment to play from a list of choices.
This loop is driven by changes to the game state.

The current Moment will change game state values after it completes.
All remaining Moments are then evaluated and only the ones which meet their gating conditions are included in the choice list.

(??) The story is not limited to a single thread. Multiple story threads can be played at the same time and influence each other. 

## The game editor
The editor allow you to navigate and edit live game objects in real-time. It also links with the game proper so the editor always navigates to the current game moment being played.

The editor also includes a debugging section that displays (and will eventually edit) the game state as you play.



## Documentation

+ [Game objects](objects)
+ [Commands](commands)
+ [State](state)
+ [Initial state](initial_state)
+ [Moving to a new situation](new_situation)
+ Choices
+ Conditions
+ Filtering situations
+ Filtering moments
+ Repeating scenes
+ Forbidden scenes
+ Markup (dialogs, choices, header, title area)
+ Additional css
+ Mini-games
+ Folders
