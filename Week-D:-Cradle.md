# Tuesday
On Tuesday, we installed new feet on the 18 hammering pistons.  The old feet were simply rubber cylinders with holes, held in by friction at various depths.  The new feet are made of a solid plastic, which has been tapped.  Because the feet are solid and might break the strings, we plan on gluing rubber pads onto the bottom of the feet at a later date.  To secure the feet, we put a small nut onto the piston, followed by the foot.  We screwed them all up as high as they could go, then twisted the nut backwards, into the foot, to lock them in place.

We performed a similar operation on the mute pistons to secure them in place.  However it is now apparent that we'll need to move the mute pistons to the ends of the strings.

# Wednesday
On Wednesday, I wanted to work on something different.  I got Jacob setup on the Guitar so he can try out his MIDI files without me, but he soon discovered a few bugs in my code.  For instance, for a tab that can be played in any position (open strings and no notes), I set `Position.fret=-1`.  This is used in my pathfinding code to create `FretNode`s at every fret.  However, when playing back the song, for each `FretNode`, I would check the fret with `FretNode.positions[0].fret` instead of `FretNode.fret`.  Usually this wasn't a problem, but when `Position.fret==-1`, the `Guitar` would play `FRETS[-1]`, which is the highest fret.  This was an easy fix, as `FretNode.fret` held the intended fret.  I did, however, have to iterate through all the `Position`s to update their frets because `Guitar.set_positions` relies on `Position.fret`.

Working with Jacob on the side, I started looking at the Newton's Cradle.  We wanted something completely different, so I created a branch and deleted most of the GUI code.  

Unfamiliar with the intricacies of Kivy, I started by created a simple `Widget`, `Ball` which was a gray circle.  I eventually added some touch listeners and printed to the console when touch events were detected.  Interestingly, all events are passed to every `Widget`, so I have to make sure touch events collide with my ball using `Widget.collides_with`.  This method using the AABB (Axis-Aligned Bounding Box) of the `Widget`, which is a rectangle, but close enough to the circle that it likely won't be a problem.

The next step was to add strings.  To do this, I created a `BallString`:
```
<BallString>:
    canvas.before:
        PushMatrix
        Rotate:
            angle: self.rotation
            origin: self.center
    canvas:
        Color:
            rgb: 0.8, 0.8, 0.8
        Line:
            width: 5
            points: [root.center_x, root.center_y, root.center_x, root.center_y - 400]
    canvas.after:
        PopMatrix
    Ball:
        id: ball
        center_x: root.center_x
        center_y: root.center_y - 400
```
```python
class BallString(Widget):
    rotation = ObjectProperty(0)
    ball = ObjectProperty(None)
```

I can rotate the `BallString` about the attachment point by setting `BallString.rotation`.  I added `ROT_LEFT = -35`, `ROT_RIGHT = 35`, and `ROT_DOWN = 0` to the `BallString` class.  However, this broke my event listeners as `Widget.collides_with` ignores all canvas transformations.  To overcome this, I have to add my own transformation code.  Luckily, the only transformation is a rotation about the widget's root, which is easy to implement:
```python
# touch is event's position
v = Vector(touch.x, touch.y)
v -= ball_string.pos # root pos
v = v.rotate(ball_string.rotation)
v += ball_string.pos

# test collision with AABB widget box:
if ball_string.collides_with(v):
    ...
```

To organize the `BallString`s, I created a `Cradle` `Widget` with 5 `BallString`s:
```
<Cradle>:
    BallString:
        center_x: root.center_x - 300
        center_y: root.center_y

    BallString:
        center_x: root.center_x - 150
        center_y: root.center_y

    BallString:
        center_x: root.center_x
        center_y: root.center_y

    BallString:
        center_x: root.center_x + 150
        center_y: root.center_y

    BallString:
        center_x: root.center_x + 300
        center_y: root.center_y
```

To move the balls around beautifully, I added some fancy animations.  Kivy makes this super easy to do:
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

I started with a simple `down -> left -> right -> down` loop when a ball was touched, but soon implemented swiping.  Swiping can be implemented by recording the down position, and subtracting it from the up position.  If a touch moves more than 50 pixels, I consider it a swipe, otherwise it is a tap.

To handle these events, I had to create some rules governing ball behavior:
* Each ball may be swiped left, right, or down, or tapped.
* Tapping a ball that is left or right will bring it down.
* Tapping a ball that is down will move it a random position.
* Swiping a ball will move it in that direction, pushing any balls that need to move.  No balls are pulled.
* The left-most ball cannot go right, the right-most cannot for left.

I also modified ball image for integration tomorrow, because the old one had a black border

![](https://i.imgur.com/gGuPm1f.png)

# Thursday

I added the new Image to the program, replacing my gray circle in `Ball`.  I now have to rotate the canvas so the ball is drawn with the correct shadow/reflection:
```
<Ball>:
    size: 150, 150
    canvas.before:
        PushMatrix
        Rotate:
            angle: -self.parent.rotation
            origin: self.center
    canvas.after:
        PopMatrix
    ...
    Image:
        source: "Kivy/Images/steel_ball_crisp.png"
        pos: root.pos
        size: root.size
```


On Thursday, I showed the new GUI to Mr. Shaeer, had other students try it.  We settled on a few changes:
* If a ball is left, and swiped right, it will move down.
* Tapping a ball that is down should be more predictable.
* Some visual and implementation bugs with rapidly tapping/swiping balls need to be fixed.

The first was easy to implement, I just added an `if` in the `ball_left` and `ball_right` functions of the `Cradle`.

For the second, I created a new attribute for `BallString`, a string named `name`.  `Cradle` sets `name` to `"left"`, `"middle-left"`, `"middle"`, `"middle-right"`, and `"right"`.  Then I use a series of `if`s to move the ball according to its name.  `"middle"` always goes right.

The third was a little tricky, so I held off until Friday while taking note of the bugs.

I also wanted to understand and clean up the hardware code for the Newton's Cradle.  I created some helper functions to set speeds and positions for the vertical and horizontal motors.  I was able to reuse the constants from the old program (although they seem pretty random), which was nice.  By the end of Thursday, I had remade the scooping code for situations with fewer than 5 balls.

# Friday
There were three main causes for the bugs I noticed on Thursday:
* multiple touches
* invalid states because of animations
* swipe/tap mishap

I created a global field in Ball so I pay attention to one touch at a time.  

I created a new attribute, `r` that holds the state of the `BallString`, separated from its animated `rotation`.  I changed all of my code to use this attribute, except for the animations.

There was also an edge case where touches would be considered neither taps nor swipes.  I fixed this and made it such that swipes greater than 150 pixels do not wait for a `touch_up` event.

I also finished the code for 5 ball scoops, meaning the project was again fully functional.  

Notable hardware code changes:
* Faster scoops as some of the 5 ball scoop movements are now parallelized
* Faster release (moving slowly before dropping does nothing)
* Cleaner code

When we return to break, I'll check in with Mr. Shaeer again before either returning to the Guitar or moving to another project.