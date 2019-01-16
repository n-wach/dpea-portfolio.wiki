# Monday

On Monday, we tried starting up the Guitar for the first time since our return from MOXI.  Unfortunately, it kept failing calibration.  Blake suspects it is an encoder problem and will work on it.

In the meantime, Jack, Jacob, and I began to work on moving the mute pistons.  We loosened the strings, detached the intonation bar, and removed the piece that holds the strings taught.  

Bridge was held on by force of strings and we could not attach anything.  We removed thumb screws, hoping to make a new piece that had a threaded opening on top for us to attach pistons.

Unfortunately, we were unable to find a screw with matching threads.  Eventually, we found one--an M8x1.25 metric socket head.  Despite spending the rest of the day looking for a second, we were unable to locate one.  We knew they were used in Metric 8020 Anchor Fasteners, likely the source of this one.  Unfortunately, all of these had been put into projects in an attempt to get rid of them.  We ended up calling a local supply shop, [Specialty Tool and Bolt](http://www.specialtytoolandbolt.com/), and I planned to pick them up after school that day.


# Tuesday

On Tuesday, with 3 stainless steel M8x1.25 30mm socket head cap screws in hand, we set about designing and machining some new fasteners.  We settled on the following design:

[Image]

We spent the remainder of the day manufacturing them, but ruined one of the 3.  Luckily, we had purchased a spare and would be okay besides the minor set back.

On Tuesday we also received our MIDI Synthesizer.  However, it wanted either a USB A or MIDI input, which we were unable to transmit from our Surface Tablet or Raspberry Pi.

# Wednesday

On Wednesday, Jack finished up the parts while I played around with our new miniEngine MIDI Synthesizer.  

I tested a software synth on the Pi with no luck.

Eventually, I came across this image from an [Arduino Guide to MIDI](https://www.arduino.cc/en/tutorial/midi):

![](https://www.arduino.cc/en/uploads/Tutorial/MIDI_bb.png)

Using one of the Arduino Digital Outs with `SoftwareSerial` on a DPEA Arduino Multi-interface board, I was able to send a simple chord progression to the device.

Then, with help of my RS-485 Library, I added two new Callables to the Arduino in the Guitar project, forward_midi and reset_midi.

These simply forwarded MIDI bytes from the Pi, or sent ALL_SOUND_OFF commands to each MIDI channel.

Then, I wrote a simple Python script to read in all MIDI messages of a MIDI file and send them to the Arduino.  I was very pleased to see that the synthesizer supported multiple channels and the automatic configuration of their programs.  It played every MIDI file we could throw at it, although there seemed to be some lag that caused the Python script to slow down at times.  I planned to further investigate this tomorrow.

# Thursday

Newton’s Cradle

Added progress bar

Removed pause screen

Set_visible


# Friday

Kivy got messed up

Worked on trying to fix kivy, strange issues

Tried making new image

Blake installed new Encoder

Did some shopping to find Mixer and Compressor


