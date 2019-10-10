### Name
The name of your world.

### Actions
_Export:_ Export the world as a mosi file or as plain text. (If you want to export your game in a playable form, open the Play Preview and hit the Share button.)

_Import:_ Import a world from a mosi file or from plain text.

_Random:_ Replace all the [[rooms]] with randomized ones, generated from your [[sprites]].

_Clear:_ Clear all [[rooms]], leaving you with a blank slate.

_Reset:_ Factory reset! Clears all [[rooms]], deletes all [[sprites]], [[palettes]], and [[music]], then generates a new world from scratch.

### Map
The map of your game world. Select a [[room|rooms]] to edit it.

### Scripts
Open up the [[script|scripts]] panel for the world.

_On Start:_ This script runs when the game first starts. If you want to do a title screen for instance, you could put this as your on-start script: `{position fullscreen}{world-name}{/position}`

### Wrap
You can make the world map wrap on the horizontal or vertical edges. For example, if you make the world wrap horizontally, the player can walk to the left of the left-most room and end up on the right of the right-most room and vice versa - if you turn off horizontal wrapping, the player simply can't progress past the edge of the world.

### Resize
Change the size of the world, [[rooms]], and [[sprites]]. Keep in mind that this will clear your existing entities, so it's best to do this only at the start of a new game.

### Font Settings
_Text Resolution:_ How big dialog appears compared to the rest of the game. For example, at x2 resolution you get twice the number of pixels, so you can use larger fonts - or just fit more text on the screen at one time.

_Text Direction:_ Alternate the direction text is written, from left-to-right (for English, Spanish, French, etc) to right-to-left (for Arabic, Hebrew, etc).

_Import Font:_ Import a Bitsy font file. You can snag some good ones from [Bitsy itself](http://ledoux.io/bitsy/editor.html)!

_Reset Font:_ Remove a custom font and return to the default ascii_tiny font.