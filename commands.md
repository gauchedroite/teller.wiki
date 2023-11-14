# Commands

## Regular text

```
Joe and April burst through the doors into a clean, well-lit seminar room.
```

Text not starting with any symbol is displayed as a paragraph. 
Of course, there can be more than one sentence per paragraph.
An empty line separates paragraphs.

Multiple paragraphs can be written in a single line by splitting them with `/`.
This shorthand notation can be useful when a number of short paragraphs are strung together like this:

```
No way!/Stop it!/You crazy or what!
```

This will show up as three paragraphs.

## Comments
```
/*
The river is dead.
*/

//The river is dead.
```

A block of text enclosed between a starting `/*` and an ending `*/` is ignored.

A `//` at the beginning of a line comments out a single line.


## Actor
```
.a Jack/moody
(walking through the door)
Okay, okay. Take it easy./There's no one here.
```

The default representation is to have the actor name showed centered and in upper case.
There can also be an optional "mood" image name after the actor name that will show up in the left margin.

There can also be a "parenthetical" line just below the actor.
Parenthetical are used less to express emotions than to indicate some bit of action.
As in movie scripts, they appear between the actor name and the dialog text.

Following this command is the dialog text, which must fit in one line.
When more than one paragraph is required, simply use the paragraph splitter character `/`.

Mood files are located in the `game/assets` folder. If it doesn't have a file extension, it is assumed to be `.jpg`. In the example above, the file to display is `moody.jpg`.

## Background
```
.b filename /w
```

Replaces the current background and wait for a user click if `/w` is specified.
The `filename` asset name can be an image or an html file from the `game` folder.
When no extension is specified `.jpg` is assumed.

The bare filename (without file extension) is added as a css class to the `body` tag.

## Inline
```
.i filename
```

Inserts an inline image in the text flow.

The image source is the `game/assets` folder.
When no extension is specified `.jpg` is assumed.

## Do
```
.d Ram into the door
```

Show some text that has to be clicked on to continue the game.

## Dice
```
.d2 I hate that noise!
```

Show a text snippet only once every `x`. 
In this example, only show the text one time out of 2.

This is used to add variety in text generation.

## Header
```
.h Chapter 2/Painted flies on the walls/chap2-css
```

Present a full screen page with a title and an optional sub-title and wait for the user click.

The third parameter is the name of a css class that will be added to the page.

## Mini-game
```
.m Fight the Boss /mini-game.html /You succeded => .r yes /You failed => .r no
```

Pause the story and play a mini-game.
Determine the state change to apply according to the player success.

## Wait
```
.w
```
Wait for a user click.

## Title
```
.t Catastrophic Success
```
Display a title in the title area.
