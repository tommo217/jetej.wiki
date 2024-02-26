## Box collector game
```
<game>
score: 0
background: black
init: create(Player, 50, 50), 
create(Box, 400, 200),
create(Wall, 0,0), 
create(Wall, 500, 0),
create(Bound, 0, 0),
create(Bound, 0, 300);

 
<object>
name: Player
image: hexagon
speed x: 50
speed y: 50
update: velocityControls(), checkEnd();
 
<object>
name: Box
image: orange-square
have collision: false;

<object>
name: Tri
image: triangle
have collision: false;

<object>
name: Wall
image: transparent
width: 10
height: 300
mass: -1;

<object>
name: Bound
image: transparent
width: 500
height: 10
mass: -1;

<event>
object1: Player
object2: Box
actions: delete(object2), 
create(Tri, random(10, 490) , random(10, 290) ), 
create(Box, random(10, 490) , random(10, 290) ), 
increaseScore(1);


<event>
object1: Player
object2: Tri
actions: delete(object2), 
create(Tri, random(10, 490) , random(10, 290)), 
increaseScore(-1);


<function>
name: checkEnd
body: 
{
    if (game.score > 3, winGame())
    if (game.score < 0, loseGame())
};
```


## Breakout Game

```
<game>
score: 0
background: black
init: create(Bouncer, 250, 290),
create(Ball, 250, 270), 
create(B1, 0, 0), create(B1, 50, 0), create(B1, 100, 0), create(B1, 150, 0), create(B1, 200, 0),
create(B1, 250, 0), create(B1, 300, 0), create(B1, 350, 0), create(B1, 400, 0), create(B1, 450, 0),
create(B2, 0, 20), create(B2, 50, 20), create(B2, 100, 20), create(B2, 150, 20), create(B2, 200, 20),
create(B2, 250, 20), create(B2, 300, 20), create(B2, 350, 20), create(B2, 400, 20), create(B2, 450, 20),
create(B3, 0, 40), create(B3, 50, 40), create(B3, 100, 40), create(B3, 150, 40), create(B3, 200, 40),
create(B3, 250, 40), create(B3, 300, 40), create(B3, 350, 40), create(B3, 400, 40), create(B3, 450, 40),
create(B4, 0, 60), create(B4, 50, 60), create(B4, 100, 60), create(B4, 150, 60), create(B4, 200, 60),
create(B4, 250, 60), create(B4, 300, 60), create(B4, 350, 60), create(B4, 400, 60), create(B4, 450, 60),
create(Wall, -5, 0),
create(Wall, 500, 0),
create(Ceiling, 0, 0),
create(Floor, 0, 300);
 
<object>
name: Bouncer
image: blue-square
width: 50
height: 10
speed x: 70
update: positionControls(), checkEnd();
 
<object>
name: Ball
image: white-circle
width: 10
height: 10
speed x: 80
speed y: 80
bounce: 100;
 
<object>
name: B1
image: red-square
width: 50
height: 20;
 
<object>
name: B2
image: orange-square
width: 50
height: 20;
 
<object>
name: B3
image: green-square
width: 50
height: 20;
 
<object>
name: B4
image: yellow-square
width: 50
height: 20;
 
<object>
name: Wall
image: circle
mass: -1
width: 5
height: 300;
 
<object>
name: Ceiling
image: circle
mass: -1
width: 500
height: 1;
 
<object>
name: Floor
image: circle
mass: -1
width: 500
height: 1
have collision: false;
 
<event>
object1: Ball
object2: B1
actions: delete(object2), increaseScore(1);
 
<event>
object1: Ball
object2: B2
actions: delete(object2), increaseScore(1);
 
<event>
object1: Ball
object2: B3
actions: delete(object2), increaseScore(1);
 
<event>
object1: Ball
object2: B4
actions: delete(object2), increaseScore(1);
 
<event>
object1: Ball
object2: Bouncer
actions: changePosition(object1);
 
<event>
object1: Ball
object2: Floor
actions: loseGame();
 
<function>
name: changePosition
param: ball
body:
{
    ball.speed_x = random(-80, 80)
    if (ball.speed_x < 0, ball.speed_y = 80 + ball.speed_x)
    if (ball.speed_x >= 0, ball.speed_y = 80 - ball.speed_x)
};
 
<function>
name: checkEnd
body: 
{
    if (game.score >= 40, winGame())
};

```