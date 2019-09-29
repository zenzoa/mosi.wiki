# Terms
### expression
Returns some value, that can be inserted into the dialog text or used as an argument in another function or expression. Think of this as the verb of a sentence.

### function
Performs some action in the game. Functions don't return values, so they won't show up in dialog, and you can't use them as arguments in other functions or expressions. Like an expression, you can think of this as the verb of a sentence.

### argument
A bit of information you give to an expression or function to tell it what to do. Think of these as the subjects and objects of a sentence.

### num
An integer (no floats/decimals) or an expression that returns a number

### str
A string/bit of text (cannot contain spaces) or an expression that returns a string

### bool
A boolean ("true" or "false") or an expression that returns a boolean

# Expressions and Functions
## World
### {world-name}
An expression that returns the world's name.

## Avatar
### {avatar-room}
An expression that returns the name of the room that the avatar is in.

### {avatar-x}
An expression that returns the x position (column number) of the avatar.

### {avatar-y}
An expression that returns the y position (row number) of the avatar

### {avatar-name}
An expression that returns the name of the avatar.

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

## Math
### {add [num] [num]}
An expression that adds the arguments together.

### {sub [num] [num]}
An expression that subtracts the second argument from the first argument.

### {mul [num] [num]}
An expression that multiplies the arguments together.

### {div [num] [num]}
An expression that divides the first argument by the second argument.

### {mod [num] [num]}
An expression that returns the first argument modulo the second argument.

### {random [num] [num]}
An expression that returns a random number between the first and second argument (inclusive).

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

## Variables
### {var [variable name]}
An expression that returns the value of a variable, if that variable has been set.

## Items
### {item-count [item name]}
An expression that returns the number of items in the player's inventory.