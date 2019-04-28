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

I then updated the Callables to be able to set a Channel and update a Channel's hue.

# Thursday

On Thursday, the Guitar was given approval by Mr. Shaeer to begin paneling and make a cover.  We're going to try to find some people in Advanced Manufacturing that can help us panel.  We think we can figure out the cover ourselves, though.  

Our cover is probably going to be a rectangle.  The faces will be acrylic, but the bars are going to have to be either 80-20 or some machined delrin or aluminum.  It'll be a lot of work either way, and might disrupt the visibility of the mechanisms.  

The reason why we want to add a cover is to reduce the sound of the pistons and solenoids.  To test this, I grabbed a bunch of sound-proof paneling and tried covering parts of the Guitar.  It didn't have much of an effect.  Hopefully actually paneling it would, but for now we're going to hold off on the cover and focus on other things.

# Friday

Jack's Music Box UI was ready for the Pi.  So I spend Friday Morning getting it running, and connected to the Arduino. 

This wasn't too difficult, but I had some troubles establishing a connection between the Arduino and the Pi.  I could easily connect from the command line, but when the UI started calling "set_track", the connection would break down until the Arduino was restarted.  After a bunch of testing, pulling out an oscilloscope and logic analyser, I realized the problem.  I only had 3 tracks in the Arduino's Track[], but the UI was setting all 12 tracks.  This meant that the Arduino was editing random memory, causing the problems.  I add the remaining Tracks, and the connection began working again.

During 6th, I began working on the electronic panels for the Music Box.  Unfortunately, the holes were wrong size.  They were 6-32 Clearance Holes, when they should have been smaller 6-32 holes for a 6-32 tap.  I ultimately ended up requesting  new ones be laser cut.  Hopefully I can find uses for the bad ones and avoid wasting acrylic.  

After figuring out the electronic panel dealio, I cut and stripped the power cord for the Music Box's power strip.

I also soldered a newly-delivered MIDI Output Jack for the Arduino.  Now we don't have to steal the one from the Guitar.
