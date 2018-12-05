# Monday 
On Tuesday, the Newton’s Cradle Exhibit was to be loaded onto a truck for a tour to Earl Warren and local Junior High Schools.  Before that happened, I had to finish the new UI and make sure everything was perfect hardware-wise.

I started Monday with a little bit of code cleanup.  I moved my point translation code into its own function (as it was in three places).  I also added three functions to `BallString` to make animations and state handling easier.  Lastly, I renamed constants to `UPPER_UNDERSCORE_CASE` and tried to define constants for numbers that were randomly spread throughout the code.

I then turned to the front end.  I changed the color of the “Scoop!” button to Green, and renamed it to “Start”.  I made it so the button was grayed out when all the balls were down.  However, I couldn’t get it to look “disabled”.  I tried removing the shadow from the button.  It was rather convoluted to do, and didn’t look all that great either.
```python
self.executor.children[0].canvas.children[2].shadow = None
```

I resolved to remove the button entirely, when all the balls are down.  Now, a `Label` shows up saying to “Tap or Swipe” if all the balls are down.  I attempted to animate the transition between these two.  `opacity` is a global alpha applied multiplicatively to the entire `Widget`’s tree.  Unfortunately, it does not apply to the `BorderImage` (shadow) of the `DPEAButton`.  This means that as they fade into each other, the shadow becomes very dark and visible underneath the green.  I fixed this is a bad way by putting 5 white rectangles between the green one and the shadow.  This way, the shadow is more fully blocked.  Hacks solution, but it worked...

I also put the “Newton’s Cradle” in a yellow box and made some small adjustments to the layout.

Lastly, I changed some of the scooping code in an attempt to speed it up.  This was moderately successful.  

# Tuesday

Tuesday morning, I spent some time testing the Newton’s Cradle.  There was a very rare case that would cause the scoops could rise between two balls when attempting to stop them from moving.  To fix this, I simply increased the amount of time waiting on the pause screen between scoops.  We ran some trials and it seemed to work so I handed it off to be thrown in the transport truck.

Next, Jack and I worked to merge GUI, pathfinding, and songs into master.  Luckily, all of the braches were developed in their own folders with separate files.  Nevertheless, it took quite a few attempts to get them all together using pycharm.  I recently had to enable Two-Factor Authentication for work, so logging into github was a pain.  By the end of the day we had everything under the master branch.

Unfortunately, Jack had developed the GUI on his surface tablet, and when we moved to raspberry pi, some of the graphics got screwed up.  That meant hooking up `Conductor` and `GUI` would have to wait.

During 6th period, DP News was going to come in for an interview about the Guitar.  We chose some songs to play and cleaned up a little bit to prepare.  The interview went fine.

# Wednesday

For the drawing table project, we intend to use two ODrives in parallel.  This is because a pulley system would require a redesign, and a single motor would likely tweak our linear-slides.  Before we jump straight to installing the ODrives, we want to make sure that they can work together.  ODrives need to calibrate on startup, and the high precision of their encoders might result in oscillations as the motors fight each other.  To experiment, we are modifying our ODrive testing bed to have mounts for two parallel motors.

As with every new ODrive install, we need to solder on header pins for a new ODrive circuit board.  I started working on this, but a bad soldering iron tip was giving me some trouble.  Luckily, Mr. Harlow soon came to the rescue, providing me with a brand new tip.  

Issues with Jack's GUI code continued, and somehow the kivy install on the Pi stopped working (classic `No window provider found`).  We decided to take this as an opportunity to install Paul's new image and do a fresh install of kivy and other dependencies.  Unfortunately, this image wouldn't be copied until tomorrow.

# Thursday

The majority of Thursday was spent getting the new image up to speed.  I installed our dependencies, which are now quite extensive.  We struggled with the fabled `No window provider found`, but eventually found a solution.  Adding the following code before importing Kivy worked:

```python
import os
os.environ["DISPLAY"] = ":0.0"
```

We also deleted all branches from Github, and will talk about plans tomorrow.

Paul and I also showed Mr. Harlow the improvements we’d made to giffer-reborn.  

# Friday

On Friday we discussed future plans.  Here’s the plan, we’ll see how it goes:

* `showcase` - Jacob will make a MIDI file that was a mashup of recognizable songs that sound good on Guitar

* `statistics` - Jack will be adding a way to store the number of times a song has been played as well as keeping an average rating (out of 5).

* `merging` - I will be connecting Jack's GUI code to my `Conductor` and guitar-controlling code.





