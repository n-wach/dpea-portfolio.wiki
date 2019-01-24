# Monday

Paul helped me debug kivy some more.  We’re still at a complete loss.  Paul is creating a new image for a fresh install of kivy.  Hopefully this resolves the issue.

In the meantime, I worked on drastically refactoring the Guitar project.  I’ve created a new file—composer—and moved Framing, Tabulation, and Simplification to it.  I also renamed `Guitar.py` to `hardware.py` and removed references to any music theory stuff (like the `Note` class) from the file.  

I created a more robust way to declare how the Guitar is emulated.  Now you can emulate either the Arduino (`emulate_arduino=True`), ODrive (`emulate_motor=True`) or Both (`emulate_hardware=True`).  

Playing is no longer in the `__main__` of `conductor.py`.  It has been moved into the new `Conductor` class.

# Tuesday

Continued to be stuck on Kivy issue.  New image did not help.  However, we did manage to get it working by going back a few commits in the Newton’s Cradle repo.  This hints at the crashes being a fault of my code.

During 6th, I tried removing `MyProgressBar` from my code.  For some unknown reason, this fixed the bizarre crash!  I planned on reimplementing the bar on Wednesday. 


# Wednesday

I did some experimenting with Kivy, and discovered that the cause of the crashing was a Label I’d included within the Kivy definition of the ProgressBarWidget.  I removed the label and added it separately.  Modified the loading transitions/animations a little bit, and now it works.  No idea why it was crashing from that, but don’t have time (or a need) to figure it out.

As for the Guitar, I created the `SongCache`.  To reduce file sizes and avoid recursive `pickle`ing, I created a lightweight definition of a `PathNode`.  A `PathNode` carries the minimum information required to play a `FretNode` such as the positions, fret, and duration.  All song paths are now converted to a list of `PathNode`s prior to being played or saved to disk.

Songs are saved in `Paths/vXX/` in the form `MidiFileName.play_mode`.  For instance, on `version 1.0` of pathfinding, the `Guitar.PLAY_MODE_STRUM` path of `CarryOnWaywardSon.mid` would be saved as JSON in `Paths/v1.0/CarryOnWaywardSon.strum`.  The cache can be bypassed during development by setting `SongCache.DISABLE_CACHE = True`

# Thursday

On Thursday I created the `VariableChanger` kivy Widget for the NewtonsCradle project.  The VariableChanger contains a Label above two buttons—a `+` and a `-`.  The label displays the name of a variable followed by its value, and the buttons change it in increments of 1.  

The label takes one parameter, the name of a variable as a string.  The variable must be defined within the `global` scope of the python program.  The variable is then updated as follows:

```python3
globals()[self.v_name] = self.v_value
```

Whenever the variable is changed, I update a dictionary of all variables being changed by the VariableChangers.  This dictionary is saved to `variables.json` in the project directory.  This file is read on startup and updates the values.

I’m using the VariableChanger widgets within the Cradle’s Admin Screen to make it easy to edit the horizontal and vertical offsets.  That way, the project can be calibrated and work with off-center balls without having to modify the code.  

On Paul’s new image, I was encountering a strange issue where the stepper motors would move approximately 7.74 times shorter than they were supposed to.  I will investigate next week.

No engineering on Friday due to finals scheduling.