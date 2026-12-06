# Billiard
A top-down pool table written in Python with Pygame, running on a small physics engine of its own: rolling friction, cushion bounces and elastic ball-to-ball collisions.

<p align="center">
  <img src="docs/media/gameplay.gif" alt="Gameplay: aiming the cue, placing the cue ball and breaking the rack" width="360">
</p>

## Table of Contents
- [Introduction](#intro)
  - [What it is](#what)
  - [The table](#table)
- [How to play](#play)
  - [Controls](#controls)
- [Features](#features)
  - [Aim with the mouse, pull back for power](#aim)
  - [Ball in hand](#in-hand)
  - [A full 15-ball rack](#rack)
  - [Six pockets and a debug view](#pockets)
- [How it works](#how)
  - [The game loop](#loop)
  - [From a mouse drag to a shot](#shot)
  - [Friction and stopping](#friction)
  - [Cushions](#cushions)
  - [Ball-to-ball collisions](#collisions)
  - [Pockets](#pocket-code)
- [Running it](#running)
- [Project structure](#structure)
- [Summary](#sum)
  - [Known issues](#issues)
  - [Ideas for later](#ideas)
- [Links](#links)

## <a name="intro"></a>Introduction
### <a name="what"></a>What it is
Billiard is a single-window pool game from February 2022. There is no game engine and no physics library behind it: every ball is a position and a velocity vector, and the whole simulation, from how a ball slows down to what happens when two balls meet, is about 350 lines of Python on top of Pygame's drawing functions.

The focus of the project is the physics. There are no turns, scores or fouls yet: you get the table, the cue and fifteen balls, and you can play shots for as long as you like.

### <a name="table"></a>The table
The window is a 400 x 800 pixel table seen from above, with a dark wooden cushion around a green felt. It has the six pockets of a pool table: one in each corner and one in the middle of each long side. The cue ball starts at the top and the rack sits near the bottom.

<p align="center">
  <img src="docs/media/aim.png" alt="The table at the start of a game, with the cue pointing at the mouse" width="300">
</p>

## <a name="play"></a>How to play
Move the mouse around the cue ball to aim. The cue always points from the cue ball toward the mouse, and the ball is struck the other way, away from the mouse, the same way you would hold a real cue.

To shoot, press and hold the left mouse button, drag the mouse **down** to pull the cue back, and let go. The further you pull, the harder the shot. While any ball is still moving the cue is hidden, and you can take your next shot once the table is still.

### <a name="controls"></a>Controls
| Input | What it does |
|---|---|
| Move the mouse | Aim: the cue points from the cue ball toward the cursor |
| Hold the left button and drag down | Pull the cue back. The aim locks where you pressed |
| Release the left button | Shoot. A pull shorter than 50 px cancels the shot |
| Hold `A` | Ball in hand: the cue ball follows the mouse |
| `=` | Toggle the debug view that shows each pocket's full size |
| Close the window | Quit |

## <a name="features"></a>Features
### <a name="aim"></a>Aim with the mouse, pull back for power
When you press the mouse button, the game remembers where you pressed and locks the aim on that point. Dragging down then slides the cue back along the same line, so you can see the gap between the tip and the ball grow as the shot gets stronger. The cue is drawn up to 200 px back, which gives a cue ball speed of 300 px/s.

<p align="center">
  <img src="docs/media/power.png" alt="Pulling the cue back: the tip moves away from the cue ball as the mouse is dragged down" width="300">
</p>

### <a name="in-hand"></a>Ball in hand
Holding `A` picks up the cue ball and moves it to the cursor. It is the way to put the cue ball back after it falls into a pocket, and it also works as free ball-in-hand anywhere on the table. Here the cue ball is placed behind the orange ball and sends it into the bottom-right corner:

<p align="center">
  <img src="docs/media/ball-in-hand.gif" alt="Placing the cue ball with the A key and potting the orange ball in the corner" width="300">
</p>

### <a name="rack"></a>A full 15-ball rack
The fifteen object balls are racked in a triangle near the bottom of the table, with the colours of a pool set: balls 1 to 8 are solid, and 9 to 15 are the "stripes", drawn with a thin white rim. The game doesn't draw the numbers (the code for it is commented out), so they are added on the close-up below:

<p align="center">
  <img src="docs/media/rack.png" alt="Close-up of the rack, balls 1 to 15, with numbers added for this picture" width="400">
</p>

The cue ball is heavier than the others (mass `1.73` against `1`), so after a straight hit it keeps rolling forward a little instead of stopping dead.

### <a name="pockets"></a>Six pockets and a debug view
The corner pockets have a radius of 50 px and the side pockets 40 px, and part of each one is hidden under the cushion. A ball drops as soon as its centre crosses into a pocket's circle, so it doesn't need to be fully over the hole. Pressing `=` draws the pockets on top of the cushion, which shows each pocket's full circle:

<p align="center">
  <img src="docs/media/holes.png" alt="A side pocket in the normal view and in the debug view, where the full circle covers the cushion" width="440">
</p>

The clip below is a whole game, from the break until the table is empty, at three times the real speed. The [full game at real speed](docs/media/full-game.mp4) is also in the repo as an MP4.

<p align="center">
  <img src="docs/media/full-game-3x.gif" alt="Timelapse of a whole game, clearing all fifteen balls, at 3x speed" width="270">
</p>

> All the clips and screenshots come from the game's own code. The mouse was driven by a script, and the cursor and the `A` key label are drawn on top so you can follow the input.

## <a name="how"></a>How it works
The code is split into four files: `main.py` runs the window and reads the input, `board.py` holds the table, the balls and the pockets, `functions.py` holds the maths, and `interface.py` has a small text helper.

### <a name="loop"></a>The game loop
Each pass of the loop measures how long it took and hands that time to the physics, so the balls move the same distance per second whatever the frame rate is:

```python
while run:
    interval = time.time()
    pygame.time.delay(8)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False
        elif event.type == pygame.MOUSEBUTTONDOWN:
            mouse_status = "pushed"
        elif event.type == pygame.MOUSEBUTTONUP:
            mouse_status = "free"
    ...
    interval = time.time() - interval
    board.update(interval)
    board.display(mouse_status, mouse)
    pygame.display.update()
```

`board.update()` moves the balls and `board.display()` draws the frame. The cue lives in `display()`, because it only matters when the table is still.

### <a name="shot"></a>From a mouse drag to a shot
`get_cue_pos()` returns a point on the line from the cue ball toward the mouse, at a given distance from the ball. The cue is drawn between two such points, and while the button is held, the line is locked to where it was pressed (`self.cue_cords`):

```python
def get_cue_pos(self, mouse_pos, distance):
    if self.cue_cords != "free":
        mouse_pos = self.cue_cords
    incline = get_m(mouse_pos, self.balls[15].pos)
    alpha = math.atan(incline)
    if(self.balls[15].pos[0]> mouse_pos[0]):
        x = -1
    else:
        x = 1
    return (self.balls[15].pos[0] + math.cos(alpha)*distance*x, self.balls[15].pos[1] + math.sin(alpha) * distance * x)
```

The pull is how far the mouse moved down since the press. When the button is released, the cue ball gets a velocity pointing from the cue's tip through the ball, 1.5 times the pull:

```python
distance = mouse_pos[1] - self.cue_cords[1]
if distance >= CUE_MIN_DIST:
    self.ball_movement = True
    self.balls[15].vel = [(self.balls[15].pos[0] - self.get_cue_pos(mouse_pos, distance)[0])*self.power_var,
                          (self.balls[15].pos[1] - self.get_cue_pos(mouse_pos, distance)[1])*self.power_var]
```

So a 50 px pull, the minimum, sends the cue ball at 75 px/s, and a 200 px pull at 300 px/s.

### <a name="friction"></a>Friction and stopping
Friction is a constant deceleration of 100 px/s². Every step, `calc_speed()` takes the ball's speed, subtracts `friction * interval`, and splits the result back into x and y along the same direction:

```python
def calc_speed(ball, friction, interval):
    v = math.sqrt(ball.vel[0]*ball.vel[0] + ball.vel[1]*ball.vel[1]) - friction*interval
    ...
    alpha = math.atan(abs(ball.vel[1])/abs(ball.vel[0]))
    return [v*math.cos(alpha)*x, v*math.sin(alpha)*y]
```

With a constant deceleration, a ball hit at speed *v* rolls *v*² / 200 px before it stops: the strongest drawn shot, 300 px/s, rolls 450 px, a bit more than half the table. Below 2 px/s (`MINIMUM_BALL_VEL`) a ball is stopped outright, so the table settles instead of creeping forever.

### <a name="cushions"></a>Cushions
The cushions are checked against where the ball *would* be after this step. If that position would push the ball into a cushion, the matching component of the velocity flips, so the ball bounces off at the same angle and without losing speed:

```python
if ball.pos[0] + vel[0]*interval - ball.radius < BORDER_WIDTH or ball.pos[0] + vel[0]*interval + ball.radius > self.size[0] - BORDER_WIDTH:
    vel[0] *= -1
if ball.pos[1] + vel[1]*interval - ball.radius < BORDER_HEIGT or ball.pos[1] + vel[1]*interval + ball.radius > self.size[1] - BORDER_HEIGT:
    vel[1] *= -1
```

### <a name="collisions"></a>Ball-to-ball collisions
Collisions are the heart of the project. Every pair of balls is tested by predicting both positions one step ahead; if the two predicted centres are closer than two radii, the balls collide:

```python
for other_ball in self.balls[self.balls.index(ball):]:
    if other_ball != ball and other_ball.on_board == True:
        vel1 = self.get_vel(interval, ball)
        pos1 = [ball.pos[0] + vel1[0]*interval, ball.pos[1] + vel1[1]*interval]
        vel2 = self.get_vel(interval, other_ball)
        pos2 = [other_ball.pos[0] + vel2[0]*interval, other_ball.pos[1] + vel2[1]*interval]
        if(get_dist(pos2, pos1) < ball.radius + other_ball.radius):
            ball.vel, other_ball.vel = handle_crash(ball, other_ball)
```

Two smooth balls only push on each other along the line that joins their centres. `handle_crash()` uses that: it rotates both velocities so the x axis runs along the line of centres, solves a one-dimensional elastic collision on the x parts, and rotates the result back. The y parts, the sideways motion, are not touched.

```python
def handle_crash(ball1, ball2):
    angle = get_angle_of_crash(ball1, ball2)   # atan of the slope between the centres
    v1 = transform_vect(ball1.vel, angle)       # rotate into the collision frame
    v2 = transform_vect(ball2.vel, angle)
    v1[0], v2[0] = calc_crash(ball1.mass, ball2.mass, v1[0], v2[0])
    v1 = transform_vect(v1, -angle)             # and back
    v2 = transform_vect(v2, -angle)
    return v1, v2
```

`calc_crash()` is the textbook result of keeping both momentum and kinetic energy:

```python
def calc_crash(m1, m2, v1, v2):
    u1 = (m1*v1 - m2*v1 + 2*m2*v2)/(m1 + m2)
    u2 = v1 + u1 - v2
    return u1, u2
```

The first line is *u*₁ = ((*m*₁ − *m*₂)*v*₁ + 2*m*₂*v*₂) / (*m*₁ + *m*₂). The second uses the fact that in an elastic collision the balls separate as fast as they approached (*u*₂ − *u*₁ = *v*₁ − *v*₂). The diagram shows a real case, computed with these functions: the cue ball clips the red ball, the red ball leaves along the line of centres, and the cue ball keeps its sideways motion and moves off to the side.

<p align="center">
  <img src="docs/media/collision.png" alt="Diagram: velocities before and after handle_crash, with the line of centres as the rotated x axis" width="760">
</p>

Because the cue ball weighs 1.73 and an object ball 1, a full head-on hit sends the object ball off at 1.27 times the cue ball's speed while the cue ball keeps 0.27 of it and follows through.

### <a name="pocket-code"></a>Pockets
A pocket is a circle. After every move, each pocket checks whether the ball's centre is inside it. If it is, the ball's number is recorded and the ball is parked off the table:

```python
def check_if_in(self, ball):
    if get_dist(self.pos, ball.pos) < self.radius:
        self.balls.append(ball.number)
        ball.vel = [0,0]
        ball.pos = [-100, -100]
```

## <a name="running"></a>Running it
You need Python 3 and Pygame 2. The game was run for this README with Python 3.13 and Pygame 2.6.1.

```sh
git clone https://github.com/Penjo989/Billiard.git
cd Billiard
pip install pygame
python main.py
```

The window is 800 px tall, so on a small laptop screen it may not fit entirely.

## <a name="structure"></a>Project structure
| File | What's in it |
|---|---|
| `main.py` | Window, game loop, mouse and keyboard input |
| `board.py` | `Board` (table, rack, cue, physics step, drawing), `ball` and `hole` |
| `functions.py` | Geometry and physics helpers: distance, slope, friction, vector rotation, collisions |
| `interface.py` | A small `text` class for drawing labels (used for ball numbers, currently switched off) |
| `cue.png` | A cue image, not used by the code yet; the cue is drawn as a line |
| `docs/media/` | The screenshots, GIFs, diagram and video in this README |

## <a name="sum"></a>Summary
Billiard is a small but complete physics sandbox: the shots, the cushions and the collisions all come from a few lines of vector maths, and they behave the way a pool table does. What it doesn't have yet is a game around the table.

### <a name="issues"></a>Known issues
1. There are no rules: no turns, no solids and stripes for each player, no score and no fouls. The pieces are partly there (`Board.turn`, each ball's `type`, and every pocket's list of balls), but nothing reads them.
2. If the cue ball goes into a pocket it stays off the table until you hold `A`.
3. `A` drops the cue ball wherever the mouse is, even on top of another ball.
4. `=` toggles once per frame while the key is down, so holding it makes the pockets flicker. Tap it.
5. The power always comes from dragging **down**, whichever way you aim.
6. The cue is drawn at most 200 px back, but the shot itself isn't capped: dragging further than that still makes the shot stronger.
7. The ball numbers aren't drawn on the balls.

### <a name="ideas"></a>Ideas for later
1. Add 8-ball rules on top of what's there: turns, solids and stripes, fouls and a winner.
2. Show the balls each player has potted, using the lists the pockets already keep.
3. Draw the cue with `cue.png` instead of a line.
4. Draw the numbers on the balls with the existing `text` class.
5. Two players over the network (`main.py` already imports `socket`).

## <a name="links"></a>Links
[Full game video (MP4)](docs/media/full-game.mp4)

[Pygame](https://www.pygame.org/)

[Linkedin](https://www.linkedin.com/in/eyal-angel-480220227)

Thanks to Benpro for helping me.
