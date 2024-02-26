# General

## Syntax
Each block must start with `<>` and end with a `;`

## Size and Position
The size of the canvas (as can be referred to by the user) is 500x300, regardless of the actual size of the canvas displayed on the screen. X-axis goes from left to right. Y-axis goes from top to bottom. Eg: Position (10, 20) is 10 to the left and 20 to the top. 

The position of an object refers to the position of the top-left corner of the object on canvas. As a result, if we want to place an object of height 10 at the bottom, the y position should be 300 - 10 because the top-left corner is 10 away from the bottom, which is at 300.

# Code Blocks
Jetej composes of a `<game>` block, followed by any number of `<object>`, `<event>` and `<function>` blocks. 

These are the built-in attributes: 

### `<game>`
 - `background`: Accepts an image name or a colour
 - `score`: Specifies an initial score
 - `init`: Accepts function call(s). It initializes the game screen with objects to be placed on the screen when the game starts.

    Eg: `init: create(Player, 50, 50), create(Box, 400, 200)` would create a player at position (50, 50) and a box at position (400, 200)

### `<object>`
 - `name` *required*
 - `image`: Must be one of the images in the box `My Images`. Custom images can be uploaded by the user. 
 - `life`
 - `speed x`: Positive values indicate right direction, negative values indicate left direction
 - `speed y`: Positive values indicate down direction, negative values indicate up direction
 - `width`
 - `height` 
 - `mass`: mass of game object for collision physics 
   *If mass = -1, mass is infinite, and object cannot be pushed.*
 - `bounce`: Specifies how an object may interact with another object. If one object has a bounce value, it bounces off other objects. A bounce value of 100 retains the speed of the object after bouncing. The lower the value is, the slower the object goes after bouncing.
 - `have collision`: Specifies how an object may interact with another object. Can only be true or false. The default is True. If both objects that come to contact have collision, one may push the other.
 - `update`: Accepts function call(s). The function call(s) will be invoked constantly while the game is on. No argument should be passed in.

### `<event>`
 - `object1`: *required*; Accepts a name of an object. 
 - `object2`: *required*; Accepts a name of an object.
 - `actions`: *required*; Accepts function call(s). The function calls specify what happens when object1 and object2 come into contact. Object1 and/or object2 can be passed in as arguments.


### `<function>`
 - `name`: *required*
 - `param`: List of parameter(s). Only valid for functions in `<event>`.
 - `body`: *required*; Requires instructions to be wrapped in `{` and `}`. Function bodies support some special syntax; [see here](#function-body). 
    

# Built-in Functions

 - `random(num, num)`: Returns a random integer between the two numbers.
 - `random(num)`: Returns an integer between 0 and the given number.
 - `create(name, x, y)`: Creates an object called `name` and place it at position (x, y).
 - `delete(object)` or `destroy(object)`: Removes the object. The argument must be either object1 or object2 in <event>.
 - `increaseScore(amount)`: Increases the score by an amount. Can take negative arguments. 
 - `positionControls()`: Movement upon pressing arrow keys or `W` `A` `S` `D`. Users can hold the key for continueous movement. Speed x and speed y specifies the speed of the object upon key press. Speed x and/or speed y should be set to a non-zero value for it to move along an axis. One of positionControls() and velocityControls() should can should only be present on one object.
 - `velocityControls()`: Change of direction upon pressing arrow keys or `W` `A` `S` `D`. Speed x and/or speed y should be set to a non-zero value for it to move along an axis.
 - `winGame()`: Ends the game and displays a winning message.
 - `loseGame()`: Ends the game and displays a losing message.

# Function Body
Function body, wrapped in `{` `}` symbols support the following syntax: 

- Function calls
  `foo()`

- If statements
  `if( a == b, doA(), doB() ) `
  `if( a == b, doA() )`

- All logical comparisons (`==` `!=` `>` `>=` `<` `<=`) are supported, as well as `not`, `and`, `or`. 

- Object attributes: 

  If an object reference is passed in parameter (eg: `param: object1`), the following attributes can be accessed:  

  `object1.speed_x`, `object1.speed_y`, `object1.life`

  `game.score` is global reference acceassible from any function body
  
- Variable Assignments: 
  `player.life = player.life + 1`

# Simple Examples 
## Hello World

```
<game>
init: create(Player,50,50);
 
<object>
name: Player
image: circle
speed x: 20
speed y: 20
update: positionControls();
```
This creates a circle that the payer can control with arrow keys or `W` `A` `S` `D`

## Generate 4 walls

```
<game>
init: create(Wall, 0,0), 
create(Wall, 500, 0),
create(Bound, 0, 0),
create(Bound, 0, 300);


<object>
name: Wall
image: circle
width: 10
height: 300
mass: -1;

<object>
name: Bound
image: circle
width: 500
height: 10
mass: -1;
```

This generate 4 walls around the game window. Users can use this as a template to create a maze-like level. 

For full game examples, see [Sample Games in Jetej](wiki/Sample-Games.md)