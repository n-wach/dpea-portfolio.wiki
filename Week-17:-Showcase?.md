Absent Monday due to sickness.

# Tuesday

Last Friday, we discovered that the resolution of the Raspberry Pi's monitor drastically impacted performance, which explained the differences between the performance on two systems using different monitors.

Because the Guitar project's wood covering was specifically sized for the larger monitor, our only choice was to reduce it using software.  The command `xrandr` allows modification of the Raspberry Pi's desktop environment and displays.  The command `xrandr --size 1280x720` sets the primary monitor's resolution to 1280x720.  

At the start of our GUI program, we simply `import os` and run the command using `os.system`:

```python
import os

os.system("xrandr --size 1280x720")
```

Now, Jack and I started fixing some of our graphics.  He flipped the Guitar image to match the physical Guitar and updated the motor movement mapping accordingly.  I fixed the code to display the pistons, as it had been displaying them out of order.  The resulting code:
```python
piston_array = self.guitar.last_values

for p in range(0, 18):
    row = p // 6
    string = 5 - (p % 6)
    current_piston = self.piston_widgets_list[string * 3 + row]
    if piston_array[p]:
        current_piston.color = (1, 0, 0, 1)
    else:
        current_piston.color = (0, 0, 0, 1)
```

Even with the lower resolution, having the GUI update at 60Hz noticeably slowed down our playing (darn Global Interpreter Lock!).  I planned to look into this tomorrow.

# Wednesday

On Wednesday, I spent time trying to speed up our song playing.  Turns out, the solution was pretty simple.

Basically, the code was executing slowly, effectively adding to each frame's delay.  To mitigate this, immediately after calling `sleep`, I record the current time.  Then, next time we sleep, I subtract the amount of time we spent processing the frame and sending commands:

```python
sleep(current_frame.duration - (time() - last_time))
last_time = time()
```

This modification made a huge difference in our playing.  It even sounded better and before we had the GUI slowing us down!

# Thursday

On Thursday, the team talked to Sean from MOXI about doing a showcase over winter break.  He was really impressed with our project and, although out of time over the entirety of winter break, gave us connections at MOXI to make a showcase possible.  We settled on January 2nd for the showcase, which was supposedly one of the busiest days of the year.

Before MOXI, we had to do a few things.
 - We taped cardboard paneling over the sides of the project to keep people from touching electronics or other parts.
 - We sent MOXI dimensions of the motor's travel and piston tubing so they could manufacture a box to protect people with curious hands
 - We worked to further improve the GUI and playing algorithms
 - Tried to arrange travel -- Jack said he would try to bring his dad's car which supposedly had a large truck

One of these improvements was the addition of an Image and Label on the playing screen that displayed the album image and name of the current song.  However, for some reason our GUI would occasionally become unresponsive or glitch.

When this happened, `Draw call returned 'Invalid Params'. Expect Corruption.` was sometimes printed in the program's output.  This was bad.

# Friday

We loaded guitar into car.  Took a while cause it was big and first 2 cars were too small.

Eventually Jacob's mom brought their [Honda Odyssey](https://shop.honda.com/odyssey.aspx), which had plenty of space.

![](https://i.imgur.com/Fi7BWuW.jpg)

According to the Honda website, the Odyssey has enough floor space to lay a stack of 4x8 plywood sheets, so you can tackle even the biggest weekend projects!

# MOXI

On January 2nd, we went to MOXI

