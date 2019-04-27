Mosi is a tool for making small game worlds!

## Overview
The top of the screen gives you a quick list of all the tabs in the tool, as well as the handy PLAY button where you can play your game at any time.

Below that are the tabs (maybe just one if your screen is small), which contain all the stuff you need to edit your game.

### World
The WORLD tab is where you'll see an overview of your whole game world. Clicking on a room within the world grid will open it up for editing.

### Room
The ROOM tab lets you place tiles within the world. Click within the grid to place a sprite, and use the sprite button to change the currently selected sprite. (Pro tip: ctrl-click to place a sprite OVER an existing sprite. Stacking sprites lets you do some cool things if you get creative!)

### Sprite List
The SPRITE LIST tab gives you a full list of all the sprites in your game. You'll always have at least one, the player avatar, but you can add more using the ADD SPRITE button. And if you end up with too many sprites to keep track of, you can name your sprites and then search for specific ones. To edit a sprite, click on its icon.

### Sprite
The SPRITE tab is where you can edit the characters and objects that live in your game world. You can draw by clicking within the pixel grid, or create animation frames by hitting the ANIMATE button. The buttons below the pixel grid give you the ability to flip, rotate, and even randomize your drawing. There are also some settings for your sprite: the WALL setting will make the sprite block the player avatar, and the ITEM setting will let the player pick up the sprite by bumping into it, adding it to their inventory. We'll get to that behavior button in a sec!

### Colors
The COLORS tab lets you change how your game looks. You can add new color palettes and edit existing ones by selecting them from the drop-down list. Once you have extra palettes you can change which one a room uses by going to the room tab, opening the menu, and selecting a palette from the drop-down list. If you add more colors to a palette, you can change which color a sprite uses by going to the sprite tab and clicking the sprite preview button. Sprites will change color depending on what room they're in, so the sprite tab makes use of whatever palette is used by the currently selected room. (Note: since some palettes have more colors than others, sprites will fall back to other colors in rooms that use more limited palettes.)

### Behaviors
The BEHAVIOR tab contains all the scripting for your sprites. You open it by clicking the BEHAVIOR button from the sprite tab. The event that triggers the script is listed at the top, starting with the basic 'on push' event that happens when the avatar bumps into the sprite. You can add actions like DIALOG, which will display text on-screen, or CONDITIONAL, which will perform an action only when the avatar has a particular item in their inventory. Normally all the actions happen at the same time, but you can use the SEQUENCE action to perform a different action each time the event is triggered. For advanced behaviors, you can use a TRIGGER EVENT action to get other sprites to do stuff - you can add a new event from the event drop-down list, and add actions that will happen when any sprite in the same room triggers that event.

### Sharing your game
When you're ready to share your game, click PLAY and then the SHARE button. This will let you download an HTML file that you can upload to itch.io, post to your own website, email to friends, or keep secreted away on your harddrive. You can also collaborate with friends or reuse parts of your game worlds by using the import/export buttons that you can find in the world, room, and sprite tabs. These let you download/upload or copy/paste the raw code for these components. (You can try editing these if you want, but they may not work properly when you go to import them again - you've been warned!) And if you want to show off your awesome game, the room tab menu has a CREATE GIF button that will let you capture the room in glorious gif-y goodness.