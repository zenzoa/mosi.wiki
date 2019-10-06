# Terms
### expression
Returns some value, that can be inserted into the dialog text or used as an argument in another function or expression. Think of this as the verb of a sentence.

### function
Performs some action in the game or affects the dialog. Functions don't return values though, so you can't use them as arguments in other functions or expressions. Like an expression, you can think of this as the verb of a sentence.

### argument
A bit of information you give to an expression or function to tell it what to do. Think of these as the subjects and objects of a sentence.

### num
An integer (no floats/decimals) or an expression that returns a number.

### str
A string/bit of text (cannot contain spaces) or an expression that returns a string.

### bool
A boolean ("true" or "false") or an expression that returns a boolean.

# Expressions and Functions
## Dialog
### [some text]
If you write plain text into the script box, it will show up as dialog in the game.

### {b}
A function that inserts a line break.

Example: `line one{b}line two`

### {p}
A function that inserts a page break.

Example: `page one{p}page two`

### {wavy} ... {/wavy}
A function that transforms the text between the opening and closing tags into animated, wavy text.

Example: `{wavy}whoa so cool!{/wavy}`

### {shaky} ... {/shaky}
A function that transforms the text between the opening and closing tags into animated, shaky text.

Example: `{shaky}spooky scary skeletons{/shaky}`

### {color [num]} ... {/color}
A function that colors the text between the opening and closing tags with the specific number from the current room's color palette (0 = background color, 1 = first foreground color, etc).

Example: `{color 1}some colorful text{/color}`

### {position [top/center/bottom/fullscreen]} ... {/position}
A function that specifies where the dialog box should be shown on the screen.

Example: `{position center}a dialog box in the middle of the screen{/position}`

Example: `{position fullscreen}a full-screen title card{/position}`

## World
### {world-name}
An expression that returns the world's name.

Example: `welcome to the world of {world-name}`

## Avatar
### {avatar-name}
An expression that returns the name of the avatar.

### {avatar-x}
An expression that returns the x position (column number) of the avatar.

### {avatar-y}
An expression that returns the y position (row number) of the avatar

### {move-avatar [optional: room name] [x] [y]}
A function that moves the avatar to the specific room and x, y position. If no room is specified, use the room they're already in.

### {transform-avatar [sprite name]}
A function that changes the appearance of the avatar to look like the given sprite.

## Sprite
### {sprite-room}
An expression that returns the name of the room that the current sprite is in. (Only available in sprite scripts.)

### {sprite-x}
An expression that returns the x position (column number) of the current sprite. (Only available in sprite scripts.)

### {sprite-y}
An expression that returns the y position (row number) of the current sprite. (Only available in sprite scripts.)

### {sprite-name}
An expression that returns the name of the current sprite. (Only available in sprite scripts.)

### {sprite-wall}
An expression that returns "true" if the current sprite is a wall. (Only available in sprite scripts.)

### {sprite-item}
An expression that returns "true" if the current sprite is an item. (Only available in sprite scripts.)

### {move-sprite [optional: room name] [x] [y]}
A function that moves the current sprite to the specific room and x, y position. If no room is specified, use the room they're already in. (Only available in sprite scripts.)

### {place-sprite [sprite name] [optional: room name] [x] [y]}
A function that adds a sprite to the given room at a specific x, y position. If no room is specified, use the room they're already in.

### {transform-sprite [sprite name]}
A function that changes the current sprite into the given sprite. (Only available in sprite scripts.)

### {remove-sprite}
A function that removes the current sprite from its current location. (Only available in sprite scripts.)

### {set-sprite-color [num]}
A function that changes the color palette index of the current sprite (0 = background color, 1 = first foreground color, etc). (Only available in sprite scripts.)

### {set-sprite-wall [bool]}
A function that changes whether the current sprite is a wall. (Only available in sprite scripts.)

### {set-sprite-item [bool]}
A function that changes whether the current sprite is an item. (Only available in sprite scripts.)

## Room
### {room-name}
The name of the current room (ie. the room the avatar is in)

### {set-palette [optional: room name] [palette name]}
A function that sets the palette of the current or given room.

### {set-music [optional: room name] [music name]}
A function that sets the music of the current or given room.

## Math
### {add [num] [num]}
An expression that adds the arguments together.

Example: `{add 5 4} is equal to 9`

### {sub [num] [num]}
An expression that subtracts the second argument from the first argument.

Example: `{sub 5 4} is equal to 1`

### {mul [num] [num]}
An expression that multiplies the arguments together.

Example: `{mul 5 4} is equal to 20`

### {div [num] [num]}
An expression that divides the first argument by the second argument.

Example: `{mul 20 4} is equal to 5`

### {mod [num] [num]}
An expression that returns the first argument modulo the second argument.

Example: `{mul 5 4} is equal to 1`

### {random [num] [num]}
An expression that returns a random number between the first and second argument (inclusive).

Example: `{random 1 4} could be 1, 2, 3, or 4`

## Comparison & Logic
### {eq [num/str] [num/str]}
An expression that returns "true" if the two arguments are equal to each other.

### {gt [num] [num]}
An expression that returns "true" if the first argument is greater than the second one.

### {gte [num] [num]}
An expression that returns "true" if the first argument is greater than or equal to the second one.

### {lt [num] [num]}
An expression that returns "true" if the first argument is less than the second one.

### {lte [num] [num]}
An expression that returns "true" if the first argument is less than or equal to the second one.

### {not [bool]}
An expression that returns "true" if the argument is false, and "false" if the argument is true.

### {all-true [bool] [bool] ... [bool]}
An expression that returns "true" only if every argument is true.

### {any-true [bool] [bool] ... [bool]}
An expression that returns "true" if any argument is true.

### {none-true [bool] [bool] ... [bool]}
An expression that returns "true" if none of the arguments are true.

### {if [bool]} ... {/if}
A function that only displays the dialog (or run the functions) between the opening and closing tags if the first argument is true.

## Variables
### {var [variable name]}
An expression that returns the value of a variable, if that variable has been set.

### {set-var [variable name] [num/str/bool]}
A function that sets the given variable to a new value (a number, string, or boolean).

### {inc-var [variable name]}
A function that increments the given variable (adds one to its value, if it's a number). Optionally, you can add a second argument to increment by a larger number.

### {dec-var [variable name]}
A function that decrements the given variable (subtracts one from its value, if it's a number). Optionally, you can add a second argument to decrement by a larger number.

## Items
### {item-count [item name]}
An expression that returns the number of items in the player's inventory.

### {set-item-count [item name] [num]}
A function that sets the number of the given item in the player's inventory (minimum 0).

### {inc-item-count [item name] [optional: num]}
A function that adds one of the given item to the player's inventory. Optionally, you can add a second argument to add more than one item at a time.

### {dec-item-count [item name] [optional: num]}
A function that removes one of the given item to the player's inventory (down to 0). Optionally, you can add a second argument to add more than one item at a time.