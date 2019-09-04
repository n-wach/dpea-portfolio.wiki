This is an overview of everything I've done as a senior in the Dos Pueblos Engineering Academy.  For specifics, please read the individual entries for each week--many will be linked here as their content is mentioned.

[Pictures](https://imgur.com/a/MGoU7Zb)

***

# Library for communicating between Raspberry Pi and Arduino

At the start of the year, I worked to develop a fast, intuitive, and versatile mechanism to communicate between a Raspberry Pi and an Arduino.  Communicating between these two boards is a really common problem in our projects, and there was a variety of different solutions out there.  Unfortunately, all of them were implemented differently, were difficult to use, and tailored for use with a specific project.  

## RS-485

RS-485 is widely used in industry for long-distance, high frequency communication.  RS-485 is consists of 4 wires: RX+, RX-, TX+, TX-.  The specification describes how to twist these wires together, and the voltages to use.  It is used for serial communication and does not describe any sort of communication protocol.  Any number of devices can be attached to a single RS-485 line.

The academy already used RS-485 to communicate between Arduinos using their Arduino Multi-Interface Boards (AMIBs) in the Carousel of Physics, and a board for a Raspberry Pi (RPi MIB) had been created to connect one of the Raspberry Pi's UART ports to a RS-485 port.  I was tasked with creating a system that would communicate across RS-485 and connect Arduinos to a Raspberry Pi.  The resulting system treats the Raspberry Pi and the Master, and the Arduinos as its Slaves.  Slaves cannot talk unless they've been talked to, in which case they respond with data, with no data, or with a command repeat request.

## Original SerialSlave

For the low level Arduino implementation, I mostly reused the code from the Carousel of Physics.  This code listened on the RS-485 Port for incoming packets.  Each Arduino had its own Address, and ignored messages unless they were sent to its Address.  

Everything starts with a Master to Slave Command Packet:

|1 byte|1 byte|1 byte       | 1 byte | 1 byte     |data length bytes|1 byte  |
|------|------|-------------|--------|------------|-----------------|--------|
|0xAA  |0x55  |slave address|command |data length |data             |checksum|

The slave can respond with either a Slave to Master with Data Packet:

|1 byte|1 byte|1 byte     |data length bytes|1 byte  |
|------|------|-----------|-----------------|--------|
| 0xAC | 0xAC |data length|data             |checksum|

or a Slave to Master No Data Packet:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |

If some part of the transmission fails (such as an invalid checksum), the slave may send a Slave to Master Resend Request:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |


## Modified SerialSlave

The old method of adding "commands" to your Arduino was modifying a switch statement in `processCommandFromMaster(byte commandByteFromMaster, byte dataLengthFromMaster, byte dataArrayFromMaster[])`.  Each case had to call either `respondToCommandSendingNoData()` or `respondToCommandSendingWithData(byte dataLength, byte data[])`.  This was a poor system that required users to dig deep into the low level communication library.

### Callables

The first improvement was the addition of the `Callable`:

```C
typedef void Func(byte dataLength, byte dataArray[]);
typedef struct callable {
  const char * shortName;
  Func * call;
} Callable;
```

`SerialSlave` requires two arrays of `Callables`.  One is stored internally as `internalCallables`.  The other is specified externally by the user as `callables`.  These are effectively concatenated into one array.  

`processCommandFromMaster` was changed so that the command byte specified which `Callable` to call with the data from master.  

Here is the current list of internal `Callables`:

```C
Callable internalCallables[] = {
  {"num_calls", numberOfCallables}, //returns number of callables
  {"get_nth_call", getNthCallable}, //returns shortName of nth callable
  {"echo", echo}, //for testing; sends back received data
  {"pin_mode", _pinMode},
  {"digital_write", _digitalWrite},
  {"digital_read", _digitalRead},
  {"analog_read", _analogRead},
  {"analog_write", _analogWrite},
};
```

### Returns

The next improvement was to simplify the act of returning data to the master.  I created a series of `returns(...)` commands.  These set a global `boolean returnWithData` to `true`, then set the global `byte[] returnData` and `byte returnLength`.  Only functions that want to return data call `returns(...)`.  After calling the `Callable`, `processCommandFromMaster` checks `returnWithData`.  If `true`, it responds with `returnData`.  

I added several `returns(...)` functions:
```C
void returns(const char* string); //returns("hello");
void returns(byte v); //returns(1);
void returns(byte dataLength, data *dataArray); //returns(dataLength, data); as in echo
```

A `Callable` can now easily respond to the master if desired.

For example, to create a `Callable` that multiplies a number by 3 and returns it:

```
#include <SoftwareSerial.h>

void setup() {
  serialSlave.open(115200, 12, 40);
}

void loop() {

}

Callable callables[] = {
  {"my_func", myFunc}
}

byte numberOfExternalCallables = sizeof(callables) / sizeof(Callable); //required

void myFunc(byte dataLength, byte *data) {
  byte i = data[0];
  returns(i * 3);
}
```

## SerialMaster

**Remember: Before using the serial port on the Raspberry Pi, you must prevent raspbian from using it.  Run `sudo raspi-config`, go to `advanced options -> serial`, disable it, and reboot.**

I created a python module capable to be able to work with the Arduinos on a Raspberry Pi.  At the heart of the module is the `SerialMaster` class.  This is basically a wrapper to a `pyserial.Serial` object listening to `/dev/ttyS0`.  

`SerialMaster` provides `send_command_to_slave(slave_address, command, command_data)`.  This sends a command packet to `slave_address` with the specified `command` and `command_data`.  This function waits for a response packet from the slave.  If it receives one with data, that data is returned.  If it receives no response, or a resend request, it resends the command (up to 3 times before returning `-1`).

The next layer of abstraction is the `Callable` class.  This class remembers an address and a command byte.  It has a `call` function which takes data and a `format_out`.  This formats `data` into a list for `send_command_to_slave`, and formats the response data into a string, list, or single byte.

The final layer of abstraction is the `Arduino` class.  This class is constructed with a reference to a `SerialMaster` and an address.  When it is initialized, it utilizes the `internalCallables` `num_callables` and `get_nth_callable` to give itself new attributes corresponding to the `shortName` of each `Callable`, and tied to a `Callable.call` with the correct `command`.

This is super powerful.  To use the `Callable` that multiplies numbers by 3, all you would have to write is:

```python3
from SerialMaster import SerialMaster, Arduino 

address = 12
my_arduino = Arduino(SerialMaster(baud=115200), address)

print(my_arduino.my_func(13)) # prints 39
```

If you have multiple Arduino objects, you should pass the same `SerialMaster` to all of them.

The library and hardware comfortably supports baud rates up to 115200, and has been used in several projects since the beginning of the year including the Air Guitar, Digital Music Box, and Gumball Machine.

For more (mostly up-to-date) information, see [Week 03: RS485](https://github.com/n-wach/Portfolio/wiki/Week-03:-RS485).

***

# Air Guitar

![Whole Guitar Top](https://i.imgur.com/UkkMAR2.jpg)

![Whole Guitar](https://i.imgur.com/blTyF71.jpg)

I worked on the Air Guitar with Jack Pearson and Jacob Dorny.

The project underwent a profound transformation through the year.  The original vision was to have pistons make chords, and then signal a user when to strum.  This was abandoned for a few reasons, leading to the current autonomous, self-playing guitar.

1. Electric Guitar pickups don't require strumming to produce sound--the vibrations in a string from simply being hit by a piston produces noise.  This meant that we would need a way to mute the strings as we switched chords.

2. Typically Electric Guitar players only strum some of the 6 strings.  This would be hard to communicate to the user.  Furthermore, the strings would need to be adjacent, which drastically reduced the amount of chords we could produce.

3. Strumming was mechanically impossible to pair with autonomous mode, which we had spent a lot of time working on.  To do both, we would need a way of removing the sorbothane insert at the end of the Guitar.

The current state of the Guitar, at least in regards to changes made by my team, will be described below.

## Hardware

### Motor

A smaller 3-phase motor was installed at the beginning of the year to replace a stepper motor, which was eventually upgraded to a larger 3-phase motor.  The motor is controlled by an ODrive and can move the carriage very quickly with high precision.

### Pneumatics

We rewired all the pistons at the start of the year.  We added an additional 4 pistons via some 24v relays in an effort to be able to mute each string individually.  These mute pistons were first positioned near the middle of the strings.  However, the height of the strings varied too greatly based on which fret was being pushed, causing the mute pistons to be ineffective.  

We next tried installing the pistons at the end of the strings, where the string heights would not vary. This involved replacing the screws for the string bridge, and tapping holes into them so we could attach a structure to the top. The new piston position was more successful, but it was very difficult to make the pistons the right height such that they would not make any vibration when they pushed down on the string or lift up, but also prevent significant vibration from strumming.  

When we decided to embrace autonomous mode and abandon strumming, around [Week 24](https://github.com/n-wach/Portfolio/wiki/Week-24:-Committing-to-Full-Autonomous), we worked to move the 6 pistons used for muting to the carriage.  This would give us 4 rows of pistons, capable of playing 4 frets.  This made a **huge** difference in our ability to play songs.

![Pistons](https://i.imgur.com/Xuvm2Zt.jpg)

The pistons can be easily bent when used incorrectly, such as when missing a string.  Their compressor also fills with water after a month, which can cause condensation and water damage to the inside of the pistons.

Piston tubing was organized using tube holders I 3d-printed out of TPU at home.

We experimented with piston and solenoid noise, and learned that adding long tubes to the exhaust was the best way to reduce noise.

![Tubes](https://i.imgur.com/wCfqOAq.jpg)

### Linear Slider

The linear slider was redesigned when we transitioned to full-auto.  The redesign made the carriage significantly less heavy, allowed us to use a bigger motor, was more sturdy, and had piston holes for all 24 pistons.  The angle of the slider was adjusted by inserting a piece of aluminum before tightening the screws.  This makes the track parallel to the neck of the guitar, without having to machine a new angled block.

### 8020

After deciding on full-auto, we took almost the entire Guitar project apart.  We had to redesign the 8020 structure.  The old design had a huge cubby-hole for a chair for someone to sit in as they strummed, and we needed more space for our electronics.  When the project was basically just a pile of parts, we made some acrylic paneling for the bottom and moved the air compressor.  We were able to reuse a lot of the 8020 parts, only needing to machine one new one.  In the end we had two new panels for electronics.

### Electrical

We removed the slushengine and installed an ODrive.  We updated the Arduino communication to RS-485. 

We added more solenoids to control additional pistons.  We redid all the wiring to the pistons.

We added an audio compressor for the Guitar audio.  We added a MIDI synthesizer.  We added a 4-channel mixer to combine to Guitar and Synth prior to the amp.  

We expanded the electronics to two panels after redesigning the 8020 structure.

We added a 5 volt power supply and fuse-box to power the amp, raspberry pi, synthesizer, and monitor.  

We fully organized all of the wiring in the project.

![Electrical](https://i.imgur.com/0Qd72RC.jpg)

### Guitar Modifications

The Guitar was heavily modified throughout the year.  The first main modification was to find and lathe new bolts for the bridge.  These new bolts would have a threaded hole to which we could attach the mute-pistons.  This plan was abandoned, but the modified bridge bolts remain.

We added machine-screw wood nut-inserts to replace the old wood screws.  The wood screws were getting loose and machine screws would be more useable.  

We modified the wiring inside of the Guitar to get rid of the Volume and Tone knobs for both the pickups.  We moved the location of the audio jack to the back of the Guitar.

Lastly, we ended up replacing the truss-rod.  In an attempt to adjust the angle of the neck by tightening the truss-rod, we stripped socket.  We tried further tightening it with a pair of pliers, eventually causing the truss-rod to break out and tear off most of the fretboard.  This revealed that the truss-rod was bent beyond repair.  We took the fretboard completely off, removed the truss-rod, and ordered a new one.  The new one required us to dremel and route a larger slot.  We re-glued down the fretboard and repainted/sealed any obvious broken paint spots.

### Casing

To prevent little people from hurting themselves or (more importantly) the Guitar, we built and installed a covering over the things that moved.  We also designed a cover for the strings, but did not have time to bend and install it.

The cover also reduced the noise of the pistons.

## Software

From a software standpoint, the Guitar was an extremely complicated project.

### Arduino

The Arduino used the RS-485 communication library.  It had 3 callables:

`set_pistons` takes 3 bytes (24 bits).  Each bit corresponded to a piston which was mapped to a pin.  Calling set pistons performed 24 digital writes to set the pistons to the correct state.

`forward_midi` simply forwarded all of the `data` to the midi serial port, which was connected to the synthesizer.

`reset_midi` sends `all_off` midi messages to the midi serial port.

### hardware.py

Connecting the software to the hardware.

#### MIDI Device

Wrapper class for a MIDI output device.  Can wrap a `pidev.Arduino` with a `forward_midi` and `reset_midi`, or a `mido` output device.  Supports sending messages in chunks of raw data if device is Arduino to reduce packet count.  

Has helper functions capable of sending timed MIDI messages for playback that won't fall behind.  Can also mute all notes and reset all instruments.

#### Hardware States

Represents a motor position and described the corresponding valid Piston positions and their notes on the Guitar.

Can specify a list of bad-sounding pistons or skip entire rows that are bad.

An important feature of the Guitar, and a fact the codebase heavily relies on, is the fact that a group of notes playable within 4 frets can only be played one way.  That means we don't need to figure out how to play them for each tabulation--there's only one, and it can be quickly calculated at runtime.

#### Guitar

The Guitar combines the Arduino and the ODrive into one object.   A Guitar can emulate its motor, which uses simple linear interpolation and saved timing data.  A Guitar can emulate its pistons, which can send played notes to a specified `midi_device`.  

The Guitar has several safety features to prevent damaging pistons.  For this reason, only interface with the pistons and motor through the Guitar class.

The `EmulatedODriveAxis` is capable of linear position interpolation using pre-recorded timing data.  It proved to be extremely useful in reducing our startup time as we no longer had to wait for ODrive acquisition, calibration, and homing.  When emulating pistons and sending notes to the synth, the Guitar could simulate real hardware conditions without any of the hardware.  We were capable of testing how songs would sound from multiple computers, or even from home.

### composing.py

Responsible for figuring out how to play a song.

#### Standardized MIDI

This handles the initial analysis and preparation of a MIDI file using `mido`:

1. Merges all tracks into one
2. Goes through all messages once:
    1. Creates a list of all instruments used in the song
    2. Records the maximum and minimum velocities for notes in the song
3. Goes through all messages again:
    1. Removes all delays before the first note is heard so the song starts immediately
    2. Updates message `time` attribute to be duration in seconds
    3. Turns `note_on` messages with `velocity` of `0` to be `note_off`
    4. Rescales message `velocity` attribute to be between 100 and 127 so everything is audible

#### Simplifier

The simplifier is capable of taking a list of notes and removing at least one of them to produce a simpler chord.

To do this, it uses the `music21` analysis library.

#### Frame

A frame represents a single moment in the song for the Guitar hardware.  It contains a group of notes to play on the Guitar and a duration to hold them.  These notes are split into sustained notes from the previous frame, and rising notes that are starting this frame.

It also contains a list of MIDI messages to send to the synth during the frame.

#### Framer

The `Framer` reads through a `StandardizedMidiSong`'s messages and determines which notes should be played by the Guitar, and which should be played by the Synth.  When it encounters a delay between notes for the Guitar, it creates a new `Frame`.  It also keeps track of the times between repeated notes and adds delays between them to compensate for the minor delays of the pistons.

#### Tabulation

A tabulation simply represents a way to play a group of notes.  It quite simply holds a Frame and a possible HardwareState that can play it.

#### Tabulator

The Tabulator takes a frame and produces a list of Tabulations.  If a frame cannot be played, the frame is sent to the Simplifier to remove notes.  This process is repeated until a tabulation exists.  A tabulation will always exist eventually.  

An important note about simplification is that when a note is removed from a frame, it is removed from all subsequent frames until it is lifted.  This means a long note that is stopped to be able to play some other note will not be replayed and ruin the song.

#### Song

A song begins its life as a list of `Frames` from the `Framer`.  In order to play a song, it must calculate a `path` through the song.  A `path` is a list of `tabulations`.  The path is generated using a weighted graph from `networkx`.  Each node is a possible tab.  For each frame, a node is generated for each tab.  These tabs are only connected to a node in the following frame if one has no notes or if they are on the same fret.  Each edge is weighted based on the pre-recorded motor movement time.  The path is generated between the first and last tabulations, minimizing motor movement.

#### Steps to produce a playable Path:

```python3
midi = StandardizedMidiSong("path to your file...")
frames = Framer.generate_frames_from_midi(midi, guitar, midi.num_tracks == 1)
song = Song(frames)
path = song.get_path(guitar) # pass a Guitar object to use its the motor data for weighting
```


### conductor.py

Responsible for orchestrating playback of a song and communicating with the GUI.

#### Conductor

The Conductor was the overarching controller of the Guitar's software.  The Conductor managed the creation of `Guitar` objects and playback of a song on a seperate thread.  

The Conductor starts a new Thread, the `play_thread`, which is what actually interacts with the hardware and file system.  This Thread is controlled through a series of `threading.Event`s.  These events are triggered via the static `play_song`, `stop_song`, `pause`, `resume`, `set_use_synth`, and `seek_time` functions of the Conductor.

The actual `play_thread` loop is rather complicated, as it must correctly handle the states of the Events and allow seeking.  Basically, it performs the following:

* Wait until not paused
* Wait until a Path is defined
* Make sure not at the end of a Path, if so, run `Conductor.ON_COMPLETE` and pause
* Fetch the current Node of the Path
* If no pistons are down, begin moving the motor to the Node's HardwareState
* Increase the amount of time the Conductor's been playing the Song
* Wait for the remaining duration of the Node (the motor may be moving during this time)
* Set the Pistons and Motor position and waits for them to catch up
* If set to play MIDI, play all of the Node's MIDI Messages, respecting their durations and using buffering
* Increment the current Node and repeat

The Conductor also provides a `get_active_guitar_info` function.  The UI interacts with the hardware solely through the Conductor.

#### Song Cache

On our trip to MOXI, we discovered the importance of minimizing time between when a user clicks on a song and when the Guitar starts to play.  We couldn't afford to reread, frame, tabulate and path every song.  Our early strategy was to keep the paths in memory, after having pathed them.  Quite simply, the Conductor would saved any new paths to a dict, where the key was the name of the Song.  This worked, but the dictionary needed to be repopulated on every startup.  It also began to use a lot of memory as we continued to add songs.

Thus, the SongCache was created.  It manages a folder containing all of the paths of our songs.  The paths are saved as a [pickled](https://docs.python.org/3/library/pickle.html) `list` of `Nodes`.  All songs are now loaded by calling to the SongCache's `fetch_path` function.

If the Song has already been pathed with the current algorithms, a path is unpickled from the disk and returned.  Otherwise, the path is generated, pickled to the disk, and returned.

The SongCache can be disabled, and has functions to help populate the cache with all possible Songs.

#### Path Node

One problem I encountered with the SongCache, was circular references within the Path.  Furthermore, the Nodes contained references to lots of information unnecessary for playback, which slowed down pickling and unpickling while also consuming more disk space.  The solution was to create a minimal `PathNode` which was a stripped down node from the Song's path.  It saves the following:

* frame.all_notes
* frame.midi_messages
* frame.guitar_channel
* frame.previous_frame.all_notes if frame.previous_frame else []
* frame.duration
* frame.msg_duration
* tabulation.state

Even the most complicated songs, once pathed, now only take up a few kilobytes of space.

### GUI

The GUI was created mainly by Jack Pearson.  Features include:

* Album art
* Song rating system
* Best Songs screen which uses statistics and ratings to suggest top songs
* Live animation of Guitar
* Ability to seek through a song

Pictures:

![Best Songs Screen](https://i.imgur.com/qFeDZuf.jpg)

![All Songs Screen](https://i.imgur.com/B1lSnNQ.jpg)

![Playing Screen](https://i.imgur.com/WojEmVi.jpg)

***

# Newton's Cradle

A few months into the year, I took a break from the Guitar to revamp an older project, the Newton's Cradle:

![Full Cradle](https://i.imgur.com/hIQGFM9.jpg)

My main contribution was a new GUI.  Working on the new GUI taught me a lot about [Kivy](https://kivy.org), especially graphics, touch events and animations.  The GUI is very easy to use.  You can drag the balls to the desired location on the screen, then press a button to cause the machine to release them from there.

![Cradle GUI](https://i.imgur.com/oyjbdUd.jpg)

I also rewrote some of the hardware interfacing code to be faster.

Because the Newton's Cradle slowly falls out of calibration, and can't always be recalibrated to the same spot, it was important for us to have a way to fine tune the stepper positions.  To do this, I created a very useful widget for the Admin Screen.  This widget is constructed with a variable name.  It loads values from a JSON file, and writes them to the global variable of the same name.  The widget contains a label to display the current value, and +/- buttons to adjust the value.  It automatically updates the global variable and saves to the JSON file.  Several of these widgets were added to the AdminScreen to allow calibrating the exhibit without modifying source.

![Cradle Admin Screen](https://i.imgur.com/ZGtnQgT.jpg)

***

# Music Box

The Digital Music Box project consists of a spinning drum with 12 tracks.  The drum is filled with holes which magnetically hold steel pins.  As the drum is rotated by a motor, the pins move over 12 barrel metal detectors.  Each detector is configured through the GUI to correspond to a specific note and instrument.  By moving pins and settings notes, people can make songs.  

The Raspberry Pi displayed the GUI and communicated with the Arduino and an ODrive.  The ODrive controlled the motor used to rotate the drum.  The Arduino read the sensors, controlled an LED strip, and sent MIDI messages to a MIDI synth.

## Raspberry Pi and GUI

![Track config GUI](https://i.imgur.com/Y5gefZa.jpg)

As with the Guitar, the majority of the Music Box GUI was made by Jack Pearson.  

I personally added a screen that displayed instructions to recreate Twinkle Twinkle Little Star and Ode to Joy, which could be easily expanded for any new song. 

Each track has a color to help distinguish it from the other tracks.  The track has a hue corresponding to the instrument, and a varying saturation corresponding to the note.  These colors are mirrored by an LED strip next to the metal detectors.  In addition, the LED brightness changes when a sensor is triggered.

![Song loading GUI](https://i.imgur.com/Dt7AWlz.jpg)

## Arduino

I also worked with Jacob Dorny to write the Arduino slave that handled the sensors and MIDI output.  This was built upon my RS485 communication framework and was pretty easy to implement.  The program contained 3 `Callable`s:

* `reset_midi` - sends `all_off` commands to all 16 midi channels
* `forward_midi` - forwards packet data to MIDI device, used for updating channel programs
* `set_track` - used to configure a `Track`

The program contained an array of 12 `Track` structs:

```C
struct Track {
  byte pin;
  byte previousState;
  byte note;
  byte volume;
  byte channel;
  byte led_id;
  byte sat;
  int hue;
};
```

`set_track` took a track index, and set it's channel (instrument), note, and HSV color info.

The color's HSV value depends whether or not the corresponding sensor is triggered.  The Arduino's main loop is constantly checking the sensors and updating the LED strip and sending commands to the synth when there is a change.

The Arduino worked very well.  It did take a while to properly initialize the LED strip (Adafruit NEOPixel strip), and there were some edge cases that needed addressing.  For instance, if a track changed while its note was being played, it wouldn't turn off.  This was fixed by turning off a track's note if it was changing.

This project was successful at Maker Faire, and Jack polished my song composition GUI over the Summer.

It's still a mess though:

![A mess](https://i.imgur.com/0cv4d7o.jpg)

***

# Other contributions

## Kivy and Raspberry Pi

Graphical lag is unavoidable on a Pi, but there are a few things you can do to mitigate it.

### Window Providers

One of the most common issues we encountered when working with Kivy on Raspberry Pi was that of a missing or misconfigured Window Provider.

On Raspberry Pi, you want to use `egl_rpi`.  Alternatives like `sdl2` do not run on the GPU.  They run on the CPU and will be incredible laggy.  

When you do switch to `egl_rpi`, you might get a black or white screen instead of seeing your app.  Your program may seem to work for a while before glitching out graphically, crashing, and/or spewing errors.

This problem is caused by a lack of GPU memory for `egl_rpi`.  To solve, edit the `GPU Memory Split` under the advanced options of `raspi-config`.  We used at least 512 MB on all `egl_rpi` projects.

### Disabling Desktop

Another (moderate) performance hog is the Raspbian Desktop.  For whatever reason, Kivy is drawn over the Desktop, but the Desktop remains behind Kivy.  All touch events are sent to both Kivy and the Desktop.  That means someone can easily tap in certain areas to turn off the Pi, change settings, open a browser and play (youtube)[https://www.youtube.com/watch?v=dQw4w9WgXcQ], etc.

Once your project is ready to deploy, we recommend disabling the Desktop.  This can be done in `raspi-config`, `Advanced`, and `Boot/CLI`.  Select `CLI Autologin`.  To restore the desktop, set it to `Desktop Autologin`.

If your Window Provider is `egl_rpi`, your project should still correctly run without a Desktop, and you should notice a slight increase in speed.

### Graphical Simplification and Resolution

You can greatly speed up your GUI by simplifying your Kivy Screens.  Don't use too many widgets (such as long scrolling lists).  Whenever possible, use images or text instead of `canvas` elements--these are expensive.  Beware that heavy use of high-resolution images can slow down your GUI and consume excessive GPU memory.  Be sure to frequently clear the Kivy Image caches if you need lots of high resolution images.

You can hide lag by removing responsive Widgets like sliders or scroll panes.

If you still need to speed things up, consider reducing your display resolution, but only do this if necessary.

## MIDI Synth board

For both the Guitar and Music Box projects, we relied heavily on MIDI.  MIDI is pretty great, but it's also pretty old.  Nowadays, most synthesizers are entirely software packages.  Windows even ships with a built in MIDI synth (this allowed us to emulate the Guitar on Windows).  However, we were unsure about the performance implications of a software synth on a Raspberry Pi.  We decided to use a standalone one we found on Amazon.  It ended up being super simple to use, but it took a while to get it useable.

### Connectors

The only way we can send MIDI messages to the synth is through the MIDI port.  MIDI uses current control, so it's incompatible with a simple digital pin.  However there exist diagrams online explaining how to produce one.

Following one of these, we purchased a solderable MIDI male adapter, soldered some resistors in it, and brought it out to a simple 3 pin +/-/Signal jack for use with our Arduino boards.  It worked.

### Power

The MIDI Synth came with a battery, and we kept it plugged in most of the time, so it stayed charged.  However, we learned of several problems when it came time to plug it into the Guitar's power systems.  For one thing, it wouldn't keep a charge for very long--about 5 hours on standby.  Because we couldn't keep the synth always-on, we had to turn it on and off.  This was complicated because, to turn it on, you had to hold a power button down for 2 seconds then release it.

Our solution to the power problem was simple, we took out the battery and saw it's max voltage was 4.7v.  Then we got an adjustable voltage regulator and put it in place of the battery, drawing on our 5v supply.  

To turn on the device, I first investigated the power button circuitry, but was unable to make sense of it.  I did, however, notice that bringing a specific pin of the button to 4.7v for two seconds, then dropping it to 0 turned on the device.  An important note: keeping it high caused the MIDI synth to malfunction after about 20 seconds.

This meant that, in order to turn the synth on, I needed to produce a 2 second pulse when the project's power was turned on, then never again send a pulse (that would turn it off).

Using an Arduino was a bad idea because it would send pulses whenever the program was restarted (code updated, etc).

I eventually made my own circuit on a breadboard.  It uses a 555 timer with some large resistors and capacitors to produce a 2 second timer.  It is a monostable circuit, and to generate the initial pulse I used a capacitor.  The cap allows current to flow initially, but then stops once it is saturated.  This pulse of current triggers the monostable 555 timer once and it releases 2 seconds of 4.7v.  It is never triggered again until the project power turns off, the trigger cap drains, and the power turns on again.

For the Guitar, the setup was messy, on an actual breadboard.  For the music box, I soldered the circuit, and am pretty proud how clean it turned out.  It contains a voltage regulator to drop the 5v to 4.7.  It sends the voltage to the synth.  The 555 operates off the 4.7v, and sends the pulse out another wire into the synth.  The synth wires were soldered into the device.

![Big synth pic](https://i.imgur.com/xWLYG3p.jpg)

![Close up](https://i.imgur.com/zm1XY8F.jpg)

### Why not a Software Synth?

Someone should properly investigate software synthesizers on a Raspberry Pi.  We avoid them on the Guitar because we couldn't afford to use CPU time on anything besides the core Conductor loop and hardware calls.  Doing anything else caused us to fall out of rhythm.  The music box was given to us with very little time before Makerfaire. We knew the synth worked, and didn't want to mess with anything else.  Furthermore, the Arduino slave was monitoring the sensors and, being a slave, was incapable of sending updates to the Raspberry Pi.  By having our synth, we could control sounds at a level very close to the sensors to minimize latency.

# That's it!

That's it for my recap of my time in the DPEA senior year.  For more info, check out my individual Portfolio Entries or send me an email.  If you're a student in the DPEA and have any questions specifically about the Guitar or Music Box, Mr. Harlow can provide you with my phone number and I would be happy to come by and explain.