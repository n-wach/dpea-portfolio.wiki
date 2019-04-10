# Monday

I played around with some of the code I wrote over the break.  I played lots of songs on the Midi Synth.  They sound very good, and have correct timing.  MIDI playback is handled by the MidiDevice class:

```
MidiDevice
  __init__(self, device):
    device: Instance of Arduino or mido.ports.Output
  send(self, msg):
    send a single mido.messages.Message
  send_multiple(self, msgs):
    send a list of mido.message.Messages
    if the device is an Arduino, we send the data in batches of maximum package size to decrease packet counts/latency
  send_timed(self, msgs):
    send a list of mido.message.Messages, respecting their time value
  reset(self):
    send reset commands to midi device
```

Basically, I can go through a mido midi file's merged track, read in tempo changes and update every message's `time` attribute to be it's duration in seconds.  Then I can pass all of these messages to `send_timed`.

# Tuesday

I wanted to improve the speed of communication between the Raspberry Pi and Arduino.  However, my attempts to increase the baud rate failed.  Anything above 9600 causes the first byte read of a received packet on the Pi to be `0xff` (or rarely `0xfe`).  After this one strange byte, everything else sends correctly.  To diagnose this issue, I decided to attach an oscilloscope to the TX and RX between the devices.  However, when I went to connect the ground of the oscilloscope to the ground of the project, there were a lot of sparks.

This didn't make any sense.  The project grounds are all connected, and they should be connected to AC ground by the power supplies.  I asked Mr. Harlow, and he was equally perplexed.  We got a multimeter and began measuring things.  For some reason, the output of the 24v supply was at an equal voltage to AC ground, but the power supply's ground was 24v above AC ground--opposite to what would be expected.  After an hour or so of testing, we resolved to test a new power supply.  The new one worked as expected--ground was equal to ground.  I replaced the one in the project with the new one, and will finally use oscilloscope tomorrow.

# Wednesday

On Wednesday, I was finally able to use an oscilloscope and logic analyzer to investigate the high baud rate issues.  The data looked perfect travelling across the lines, so I wasn't sure why pyserial was reading incorrect values.  After investigating some more, I saw that the strange byte was seemingly simply added to the beginning of the return packets--everything afterwards was read correctly.  To fix the problem (although it is hopefully only a temporary fix) I discard the first byte if it isn't the expected value.

After increasing the baud rate to 115200 (a 12x increase in speed), the round trip of a `Callable` call is always around 1.5ms instead of 15-20ms.  This is significant, and resulted in a very noticeable decrease to latency in MIDI playing.

I re-profiled my program after this source of latency was removed.  I was happy to see that the program was sleeping for the vast majority of every song I threw at it.  Unfortunately, this improvement exposed a few errors in my playing methodology.  First, the background MIDI timing ignored the time spent otherwise processing the current node (moving the motor and firing pistons).  

The implementation of `send_timed` is key to understanding this problem:

```python
def send_timed(self, msgs, checker=None):
    """
    Send msgs respecting their timing info
    :param msgs: list of mido.Message to send
    :param checker: optional function to call with every message
    :return:
    """
    start = time()
    position = 0
    buffer = []

     for msg in msgs:
        if checker:
           if not checker():
               return
        position += msg.time
        delay = max(0, (start + position) - time())

        if delay > 0.01:
            self.send_multiple(buffer)
            buffer = []
        
        sleep(delay)

        if not isinstance(msg, mido.MetaMessage):
            buffer.append(msg)

    if len(buffer) > 0:
        self.send_multiple(buffer)
```

This method keeps track of how far behind playback time is from realtime, and tries to catch up, but also sends messages in batches to utilize `send_multiple` and reduce latency.  Unfortunately, this fails across multiple calls to send_timed where there are significant external delays.  The solution is to allow for a certain "starting position" for the function to catch up to.  This was easy to add.  Instead of setting `position = 0`, I add an optional param `starting_position=0` and set `position = -starting_position`.

In the main play_song loop, I keep track of the last time `send_timed` was called, and set `starting_position` to the time since then in subsequent calls.  This helped when the motor moved around and played notes. 

However, the way my frames and nodes are generated, they remove midi messages from the merged track.  This means that, over time, the midi playback can get ahead for a few nodes, as now works around time spent playing notes on the Guitar (although they are still framed, so at worst all midi messages would be sent instantly before waiting for the next frame).
The solution was another simple one--keep track of the frame message duration, and subtract that to the starting_position (because those notes are actually being played, we are moving forward in the midi file).

Playback was sounding better than ever.  There was no latency and pistons were in sync.  There was however, one problem: a high pitched whine.  We had encountered this issue before the project rebuild, but solved it by grounding the amp power supply to the motor housing.  However, all of our electronics share a common ground, and using a spare wire to connect parts of the project to ground did not alleviate the whine.  I eventually isolated the source of the whine to the audio cable passing near the motor's power cabled.  

Ultimately, I ended up putting various capacitors across the +/- of the audio cable.  I know that capacitors in parallel can act as a low pass filter for an oscillating frequency.  A 0.1uF seemed to do the trick, so I soldered it onto the audio jack of the Guitar.  Now, the whine goes away when the Guitar is plugged in!

# Thursday

When I came in on Thursday morning, the MIDI synth was flashing, signaling that its battery was low.  After turning on the project to let it charge, I realized that the USB connection was loose.  After about 30 seconds or the slightest bump, the synth stopped charging.  

I opened up the synth, and checked the battery voltage.  It was around 3.7v which, according to the labeling on the battery, was near empty.  The circuit board and usb connections looked alright.  Unfortunately, the battery's maximum voltage was 4.2v, too far above 5v to safely replace with a direct DC line.  

I experimented with a power supply to replace the battery, but did not try sending above 4.2v to the synth.  We figured it would be best to use a voltage regulator at 4.2v to power the synth.  I think it can fit into the hole where the battery was.  Jack will work on this tomorrow.

Also on Thursday, I began putting our pistons into the newly manufactured piston plate.  We're close.

# Friday

Friday morning, I wanted to solve another problem with our MIDI synth: startup.  Unfortunately, the MIDI synth does not turn on when it receives power (from either the USB port or battery).  It only turns on after the power button is held down for approximately 3 seconds.  Initially, I thought I could simply hold down the button (or solder a wire across it), but if the button is held down, the MIDI synth does not output any audio.  

The solution, using some of my knowledge from the timing chips in my 8-bit computer at home, was to use a 555 timer to send a 3 second pulse to the power button.  I first created the circuit on a breadboard.  It consists of a monostable 555, with a C=10uF and R=330K.  This creates a pulse when the trigger pin goes high.  This pulse lasts for 3 seconds, or until the trigger pin goes low, whichever happens last.  This means that the trigger pin needs to be low (less than 1.66v) before 3 seconds, and never turn on again.  I decided I would use a capacitor to connect the trigger pin to the 5v line.  

My initial design on a breadboard, worked perfectly.  The only hitch, is that power needs to be off for around 5 seconds for the trigger capacitor to drain.  I began soldering it together during 3rd, and decided to include Jack's voltage regulator on the board.  I finished by the end of 3rd, but the voltage regulator didn't seem to be working.  During 6th, I replaced it with a new one, and packaged everything up.  Worked great.

The piston plate turned out to be a little too close to the fretboard, but Jacob fixed the spacing by adding 3 washers to each screw.  I think we will have everything up and running early next week.

