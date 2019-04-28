# Monday

Wanting to get the Guitar finished as soon as possible, we started the week by trying to get the Guitar UI working again.  The UI worked first try, and Jack's "rating" system seemed to be working too.  We still need to update our `songs.json` file with all of the new songs.  We also want to add a UI button to toggle the synth on and off during playback.

On other projects, such as the Newton's Cradle, we've switched the default bootup behavior to command line, from the desktop.  This makes sure that touches that pass through Kivy won't mess things up on the Pi.  However, when we tried making this change on the Guitar Pi, Kivy was unable to find a Window Provider.  We'll talk with Paul about this, as it must be a symptom of his image.

With the MIDI synth, playback is a lot more complicated.  Despite the playback being designed for lag, the UI thread interrupts the playback frequently enough to disrupt it--the Guitar and MIDI are often desynched and sound terrible together.  I am going to have to investigate solutions to this problem.  My current idea is to figure out how to temporarily suspend the UI main loop during sections of extra time-sensitive playback.  This could be done with python's built-in threading.Lock objects, if I make modifications to kivy's core UI loop and Clock module.

# Tuesday

On Tuesday, I soldered up a new MIDI synth for the Music Box project.  Instead of having 3 random wires come out, I used one of the 3-pin connectors.  It looks much cleaner now, and can be easily connected/disconnected from the voltage regulator/startup pulse generator board.

I also made a modification to the Guitar.  Previously, if you gave it a MIDI file with no Guitar instruments, it would play everyone through the synth.  Now, it picks the first instrument if there is no Guitar.  This makes it easier for Jacob.  If a song is--for instance--only piano, he doesn't have to modify the instrument.  The guitar will just play the piano.

# Wednesday

On Wednesday, I wanted to learn how to use Neopixels.  I got an old neopixel strip, and attached it to the Arduino.  Using neopixels is surprisingly straightforward.  However, it took some time to figure out the correct model: RGB_400Hz. 

Next, I had to decide how to use the LED strip.  We want it to demonstrate which instrument corresponds to each Track, but we also want it to change when the track is activated.  I decided to use the HSV colorspace, binding instrument to hue, locking saturation to 255, and having value switch between 64 and 255.  This produced a nice affect, but was hard to program.  

To clean things up, I created a Channel struct, which simply has color_on and color_off.  They can be created with a `#define` that simply takes a hue.

I then modified Track to take an index of the Channel[], and updated the code to use the LED colors from the Track's Channel.

I then updated the Callables to be able to set a Channel, and update a Channel's hue.

# Thursday

On Thursday, the Guitar was given approval by Mr. Shaeer to begin paneling and make a cover.  We're going to try to find some people in Advanced Manufacturing that can help us panel.  We think we can figure out the cover ourselves, though.  

Possible cover designs

Sound-proofing attempt

# Friday

Getting music box UI to Pi

Connecting UI to Arduino

Debugging connection (index-out-of-bounds)

Finished integration

During 6th began working on electronic panel but holes were wrong size

Cut and stripped power strip

Soldered MIDI Output Jack to Arduino
