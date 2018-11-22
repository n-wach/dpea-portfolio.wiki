# Tuesday
Installed new feet for pistons

Used nuts to permanently secure mute pistons

# Wednesday
Got Jacob set up on Guitar

Played song in last frets

Fixed previously unknown bug with fret==-1

Made new UI for Newton's Cradle

There are some slightly complicated rules governing ball behavior:
* Each ball may be swiped left, right, or down
* Each ball may be tapped.  If a ball is right or left, tapping it is the same as swiping down.  If a ball is down, tapping will be the same as swiping it to the nearest side.  Tapping the middle ball will put 2 up on each side while keeping middle down.
* Swiping left will bring all balls to the left to the left
* Swiping right will bring all balls to the right to the right
* 5 balls cannot all be in the same direction so the left-most cannot go right and the right-most cannot go left
* Swiping down will bring all balls towards the opposing side down until it reaches a ball that is down or up in the opposite direction

The goal is to provide an intuitive and touch-efficient GUI to the newton's cradle.  Any position can be made in 3 gestures from any position (although typically only 2 or 1 are required), which I believe is suitable.

Had to figure out how to transform points from window/canvas space to widget's AABB space.  Couldn't find a good solution so I implemented my own.  It only had to rotate so was fairly simple:
```python
v = Vector(touch.x, touch.y)
v -= ball_string.pos
v = v.rotate(ball_string.rotation)
v += ball_string.pos

# test collision with AABB widget box:
if ball_string.collides_with(v):
    ...
```

Added some fancy animations, super easy to do:
```python
a = Animation(property=final_value, t=transition_function)
a.start(widget)
```
The transition function can be any string from [`AnimationTransition`](https://kivy.org/doc/stable/api-kivy.animation.html#kivy.animation.AnimationTransition), or self-defined.

In the case of `BallString` animations:
```python
class BallString(Widget):
    ...
    rotation = ObjectProperty(None)
    ROT_LEFT = 35
    ROT_DOWN = 0
    ROT_RIGHT = -35
    ...

class Cradle(Widget):
    ...
    left = Animation(rotation=BallString.ROT_LEFT, t="out_quad")
    down = Animation(rotation=BallString.ROT_DOWN, t="out_quad")
    right = Animation(rotation=BallString.ROT_RIGHT, t="out_quad")
    ...
    # ball left
    left.start(ball_string)
    # ball down
    down.start(ball_string)
    # ball right
    right.start(ball_string)
    ...
```

Modified ball image for integration tomorrow:

![](https://i.imgur.com/gGuPm1f.png)

# Thursday
Talked to shaeer, had other students try UI.  Made small changes:

ball stops in down if was up and going opposite

started reprogramming hardware

# Friday
fix animation bug by creating new attribute r

cleanup

finished reprogramming hardware; notable changes:



