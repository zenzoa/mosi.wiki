![world editor screenshot](http://zenzoa.com/mosi-wiki/world-panel.png)

### Name Button
The name of your world. Click to open the actions menu.

#### Actions Menu
_Rename:_ Rename the world.

_Resize:_ Change the size of the world, [[rooms]], and [[sprites]]. Keep in mind that this will clear your existing entities, so it's best to do this only at the start of a new game.

_Font Settings:_

* _Text Resolution:_ How big dialog appears compared to the rest of the game. For example, at x2 resolution you get twice the number of pixels, so you can use larger fonts - or just fit more text on the screen at one time.

* _Text Direction:_ Alternate the direction text is written, from left-to-right (for English, Spanish, French, etc) to right-to-left (for Arabic, Hebrew, etc).

* _Import Font:_ Import a Bitsy font file. You can snag some good ones from [Bitsy itself](http://ledoux.io/bitsy/editor.html)!

* _Reset Font:_ Remove a custom font and return to the default ascii_tiny font.

_Custom Scripts:_ Advanced feature, still in beta! Add javascript snippets that can be used in your scripts. The custom script is the body of a javascript function - for now I recommend studying script.js (line 741) in the repo to learn more about how they're used.

_Export:_ Export the world as a mosi file or as plain text. (If you want to export your game in a playable form, open the Play Preview and hit the Share button.)

_Import:_ Import a world from a mosi file or from plain text.

_Randomize:_ Replace all the [[rooms]] with randomized ones, generated from your [[sprites]].

_Clear:_ Clear all [[rooms]], leaving you with a blank slate.

_Reset Everything:_ Factory reset! Clears all [[rooms]], deletes all [[sprites]], [[palettes]], and [[music]], then generates a new world from scratch.

### World Properties

#### Scripts
Open up the [[script|scripts]] panel for the world.

_On Start:_ This script runs when the game first starts. If you want to do a title screen for instance, you could put this as your on-start script: `{position fullscreen}{world-name}{/position}`

#### Wrap Horizontal
Make the world map wrap horizontally, so that the east side of the east-most room connects with the west side of the west-most room (and vice versa).

#### Wrap Vertical
Make the world map wrap vertically, so that the south side of the south-most room connects with the north side of the north-most room (and vice versa).

### Map
The map of your game world. Select a [[room|rooms]] to edit it.
