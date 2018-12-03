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
Fixed final bugs with Newton's Cradle, let it go

Guitar merging

Guitar interview prep

# Wednesday
Soldering for ODrive

Guitar merging (continued)

* Kivy issues + new image

# Thursday
Linear slider

Guitar merging (finished)

* Kivy fixed with new image and os.environ["DISPLAY"] = ":0.0"

* Deleted all branches!

Showed Mr. Harlow some of giffer-reborn 2.0


# Friday

Created new branches:

* showcase - Jacob will make a MIDI file that was a mashup of recognizable songs that sound good on Guitar

* statistics - Jack will be adding a way to store the number of times a song has been played as well as keeping an average rating (out of 5).

* merging - I will be connecting Jack's GUI code to my `Conductor` and guitar-controlling code.






