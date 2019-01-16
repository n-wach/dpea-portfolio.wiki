# Monday

On Monday, we tried starting up the Guitar for the first time since our return from MOXI.  Unfortunately, it kept failing calibration.  Blake suspects it is an encoder problem and will work on it.

In the meantime, Jack, Jacob, and I began to work on moving the mute pistons.  We loosened the strings, detached the intonation bar, and removed the piece that holds the strings taught (called the Bridge).  

![](https://i.imgur.com/U47ydGC.jpg)

The bridge was held on by force of strings and we could not attach anything to the top.  After removing the strings, we removed thumb screws and were able to take a look at the bridge.  We hoped to make a new piece that had a threaded opening on top for us to attach pistons:

![](https://i.imgur.com/4zZ57Tn.png)

Unfortunately, we had difficulty finding a screw with matching threads.  Eventually, we found one--an M8x1.25 metric socket head.  Despite spending the rest of the day looking for a second, we were unable to locate one.  We knew they were used in Metric 8020 Anchor Fasteners, likely the source of this one.  Unfortunately, all of these had been put into projects in an attempt to get rid of them.  We ended up calling a local supply shop, [Specialty Tool and Bolt](http://www.specialtytoolandbolt.com/), and I planned to pick 3 of them up after school that day.

# Tuesday

On Tuesday, with 3 stainless steel M8x1.25 30mm socket head cap screws in hand, we set about designing and machining some new fasteners.  We decided that the flange that originally held the bridge in place was unnecessary as the rod was already changing diameter enough to secure the bridge.

We spent the remainder of the day manufacturing them, but ruined one of the 3.  Luckily, we had purchased a spare and would be okay besides the minor set back.

On Tuesday we also received our miniEngine MIDI Synthesizer.  However, it wanted either a USB A or MIDI input, which we were unable to transmit from our Surface Tablet or Raspberry Pi.

# Wednesday

On Wednesday, Jack finished up the parts while I played around with our new miniEngine MIDI Synthesizer.  I tried connecting the MIDI synth to a raspberry pi using an A to A cable, but we suspect it was power only.  I also tried to send MIDI out of an Arduino's USB Serial port into the synth, but had no luck.  

Eventually, I came across this image from an [Arduino Guide to MIDI](https://www.arduino.cc/en/tutorial/midi):

![](https://www.arduino.cc/en/uploads/Tutorial/MIDI_bb.png)

I crimped some resistors together and made a 3-pin adapter to connect a 5v digital pin into the MIDI adapter that came with the MIDI synth.  Using one of the Arduino Digital Outs with `SoftwareSerial` on a DPEA Arduino Multi-interface board, I was able to send a simple chord progression to the device.

Then, with help of my RS-485 Library, I added two new Callables to the Arduino in the Guitar project, forward_midi and reset_midi.

These simply forwarded MIDI bytes from the Pi, or sent ALL_SOUND_OFF commands to each MIDI channel.

Then, I wrote a simple Python script to read in all MIDI messages of a MIDI file and send them to the Arduino.  I was very pleased to see that the synthesizer supported multiple channels and program_change commands.  It played every MIDI file we could throw at it, although there seemed to be some lag that caused the Python script to slow down at times.  I planned to further investigate this tomorrow.

# Thursday

On Thursday, I turned back to the Newton’s Cradle.  First, I removed the PauseScreen, opting for a simple progress bar below the Cradle.  I started with a [Kivy ProgressBar Widget](https://kivy.org/doc/stable/api-kivy.uix.progressbar.html).  However, the default styling of the bar was bad, and changing would have been a hassle.  I decided to reimplement it in a more manageable fashion:

```python
class MyProgressBar(Widget):
    def __init__(self, **kwargs):
        self._value = 0.
        super(MyProgressBar, self).__init__(**kwargs)

    def _get_value(self):
        return self._value

    def _set_value(self, value):
        value = max(0, min(self.max, value))
        if value != self._value:
            self._value = value
            return True

    value = kivy.properties.AliasProperty(_get_value, _set_value)

    def get_norm_value(self):
        d = self.max
        if d == 0:
            return 0
        return self.value / float(d)

    def set_norm_value(self, value):
        self.value = value * self.max

    value_normalized = kivy.properties.AliasProperty(get_norm_value, set_norm_value,
                                     bind=('value', 'max'))

    max = kivy.properties.NumericProperty(100.)
```
```
<MyProgressBar>:
    canvas:
        Color:
            rgb: 0.8, 0.8, 0.8
        RoundedRectangle:
            pos: self.x, self.y
            size: self.width, self.height
        Color:
            rgb: 0, 0, 1
        RoundedRectangle:
            pos: self.x, self.y
            size: self.width * (self.value / float(self.max)) if self.max else 0, self.height
    Label:
        text: "Please Wait"
        pos: self.x, self.y - 50
        size: self.width, self.height
```
To make it, I copied the code for a Kivy Progress Bar and changed the Border Image into RoundedRectangles.  I also added a Label above the bar.

To make the bar move, I simply animate the `value` from `0` to `100`.  For instance, to make `progress` fill over the course of 5 seconds:

```python
Animation.cancel_all(progress)
progress.value = 0 
Animation(value=100, duration=5).start(progress)
```

As the area below the Cradle now held 3 different widgets ("Tap or Swipe" label, "Start" button, "Please wait" progress bar), I created some functions in the screen to more easily manage these.

# Friday

When I started working on the Cradle on Friday, I was immediately met with a strange, recursive error related to `kivy.properties`.  I messed around with the python interpreter and deployment options in PyCharm without any luck.  Googling was also fruitless.  I asked Paul for help and after messing with imports and doing debugging, we were still both dumbfounded.  

I started making a new image for the cradle.  I hoped that a fresh install of Kivy would solve the problem.  It would also be nice to be up to date on some of our dependencies and libraries before we ship next week.  

During 6th, Blake installed a new ODrive encoder.  We are still unsure why the current one broke.

# Sunday
Over the weekend, I did some shopping to find a Mixer and Compressor.  They would arrive on Tuesday or Wednesday.


