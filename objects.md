### Moments
Moments have two parts: a condition and a body.
Conditions have to be met for a Moment to get included in the choice list, like:

```
silent, reveal=false
```

Both `silent` and `reveal` are state variables. Here `silent` needs to be true and `reveal` needs to be false for the condition to be true.

The body for Moments is simple markdown-like text for narrative elements, commands for display and still others for state mutation.
Commands lines begin with a period and are followed by the command name and arguments. For example:

```
This line of text will be showed as is.

//This will markup Jack as an .a(ctor)
.a Jack
This is one dialog line said by Jack.

//This will .r(emember) the reveal state variable to be true
.r reveal:true
```

You can use commands to remember stuff, change the background, insert images in the text flow, fire a mini-game, etc.
Commands can be found HERE.

The game engine sports three types of Moments:
- Basic: Your workhorse narrative chunk. Happens in some specific location
- Action: A narrative chunk not really linked to a location
- Message: Narrative chunk to/from an actor

The main difference between these Moment types boils down to how they show up in the list of choices to the player.
Things like icons, text, sub-text. The game editor will also group them so they're kept together.

I found this following script sample interesting to show concepts related to movie scripts writing.
Some of the ideas are somewhat related with Moments for _teller_, for presentation and such.

[https://www.oscars.org/sites/oscars/files/scriptsample.pdf](https://www.oscars.org/sites/oscars/files/scriptsample.pdf)

### Scenes
Scenes group Moments happening in the same location.
You can attach a default background image or web page to a scene,
but you're not stuck with it as it can be changed using Moment commands.

The usefulness of Scenes is more for organization in the game editor.
They're not entities the player will actually interact with.

### Player and Actors
Messages are Moments emited by Actors, without any reference to a scene location.
You can think of them as SMS between two parties.

### Situations
Situations are containers for Scenes and Actors.
Like Moments, they have conditions that need to be satisfied.
Only when a Situation condition is true can any of the contained Scenes or Actors be played.

