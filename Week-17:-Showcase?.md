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

On Friday, our top priority was getting the Guitar loaded into a car so we could store it off campus prior to the MOXI showcase.

Unfortunately, Jack's father's car was too small to fit the Guitar without taking off the wheels.  My car was similarly undersized.

At this point, Jacob called his parents and asked about the size of their [Honda Odyssey](https://shop.honda.com/odyssey.aspx).  From the specs, his parents thought it would fit and by 11am, his mom arrived on campus in the vehicle.

![](https://i.imgur.com/Fi7BWuW.jpg)

According to the Honda website, the Odyssey has enough floor space to lay a stack of 4x8 plywood sheets, so you can tackle even the biggest weekend projects!

The Guitar was easily lifted and secured in the car with the help of a few other students.  His mom departed and the Guitar would be stored at Jacob's house until the showcase.

The rest of the day was spent cleaning up.

# MOXI

On January 2nd, we went to MOXI, arriving around 9 so we could get set up and make some software changes in a desperate attempt to resolve the `Expect Corruption` error we had been receiving.  Luckily, the first thing we tried, going back a commit to before we added the current playing song album and name, seemed to work.  With that problem solved, we were ready to go.

Nicholas, an exhibit developer at MOXI had spent over 30 years playing Guitars and was able to provide some great ideas on how to solve some of our Guitar issues.  There is a bolt in the neck of the Guitar you can access by removing a little panel.  Tightening this bolt bends the neck upwards which makes it much harder for strings to hit frets they aren't supposed to.  He also told us about intonation and how we can adjust some screws to make our notes sound better.  We were excited to experiment with this after returning to school.

The day started slowly.  Despite there being plenty of people walking around, the Guitar had trouble keeping people's attention.  It can take up to 15 seconds to process a song prior to playing it, and some MIDI files wait a few seconds before beginning the notes.  This was immediately a turn off, and people would simply walk away unless one of us was engaging them.  There were instances where a kid would run up, looking super excited.  They would tap the screen and the loading screen would display.  After only 10 seconds, they'd turn and run away.  

I decided we had to improve loading time, so I created a cache for songs that had already been pathed.  It simply stored references to the list of FretNodes corresponding to each MIDI file and fetched them without even reading the MIDI, if they had already been generated.  This meant that after having loaded a song once, it would load instantly in the future.  Unfortunately, I was not saving these paths to the disk, so the cache was lost when the program was restarted.

After adding this feature, we noticed an immediate uptick in the amount of people interacting with the Guitar.  I then made a modification to the initial MIDI parsing, to remove any delays prior to the first NOTE_ON.  We removed some of our weaker songs to shorten the list, and made the Guitar automatically path through all songs in the list on startup.  Now, after a few minutes of startup time, songs would always immediately start playing.  We were able to talk to people to the side while an almost-never-dissipating group of people surrounded the Guitar!

Our discussions reinforced our belief in the need for a more interactive way to play with the Guitar.  A lot of people found the idea of a `Strum Mode` as interesting and a good solution.  

By the time we left, we believed we had learned a lot and had a better idea of the direction of this project.



