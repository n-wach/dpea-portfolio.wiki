# Monday

On Monday, I finished installing and wiring the 12v and 24v power supplies.  These are used for the Arduino and Expansion Boards.  I was also able to install the shield over the 24v supply, but could not for the 12v.  The 12v will be next to the 5v supply and will be using a custom, larger shield to cover both of them.

During 3rd, we realized that our holes for the two shields wouldn't work.  First, the larger shield holes were too wide, and went into acrylic under the 8020.  This was a relatively simple fix, as we could just move the 12v and 5v power supplies closer together.  All the holes would be covered.

The second problem was that the shields actually wouldn't cover the sensitive parts of the power supplies.  To fix this, we had to move the two sets about half an inch closer together.  This didn't affect our wiring, and again the old holes were covered by the power supply.

Mr. Harlow ordered the 5v power supply, and it should arrive tomorrow.

# Tuesday

On Tuesday, the 5v power supply arrived as expected.  I was able to get it screwed in during 1st period.  During 2nd, I attached it to the 5v fuse block and wired in the raspberry pi.  

During 3rd, I had to find and make a power cable to connect the power supply to the power strip.  This took some time, as it had to be stripped and crimped.  I also ended up cleaning up some of the wiring between into the power strip from the key-switch.  As it turns out, the power from the wall has a polarity, and the key was wired wrong.  I was also able to get this fixed during 3rd.

# Wednesday

On Wednesday, I worked with Mr. Gibson to bend the acrylic cover for the 12v and 5v power supplies.  It was a rather large part to bend, which made it more difficult.  We set it over this heater for 10 minutes.  Then, once it was saggy, we put it on the edge of a table, using some spacers to determine where to bend.  Then we pushed it with some aluminum plates to get it bent.  We cooled it with isopropyl alcohol.  

Unfortunately, we bent the shield too much.  Furthermore, the holes in the plate did not line up with the new holes in the base plate.  In 3rd period, I designed a new part in Solidworks, and cut it on the laser cutter.  I let it heat up for 10 minutes.  However, after I started to bend it, I realized that it wasn't quite saggy enough.  This meant that the part cooled before I could get a full 90* bend.  This wasn't a terrible problem, and I personally think it's actually for the better.  The shield looks good and covers the sensitive parts, but it also no longer pushes against the wires/crimps.  The holes lined up fine, and the shield was done by end of Wednesday.

Our parts are in the queue for the router, and should be done by Friday.

# Thursday

During 2nd, I got all of our audio equipment in order.  Just a reminder, here's the setup:

```
GUITAR  ─> COMPRESSOR ─┐
                       ├─> 4 CHANNEL MIXER ─> AMP
ARDUINO ─> MIDI SYNTH ─┘ 
```

The amp and MIDI synth both take 5 volts.  The amp was already set up and working.  The MIDI synth was easy to setup.  I just ran a new 5v line from the fuse box to another one of our micro USB adapters (we use one to power the Pi too).

Next, the mixer took 12v.  It was a similar deal, running a line up from the fuse box.  The difference though, was in the plug.  The mixer had a smaller DC plug than usual, so I had to find one and solder in the power wires.  It seemed to work.

Lastly, the compressor.  The compressor ran off of 9 volts.  We did not want to risk using 5 or 12 volts, and decided to just use the included power supply, seeing as we had the extra slot in our power strip.

During 6th, after getting all of the power cables in place for the audio equipment, I had Jack help me reattach the top of the project.  I put some velcro on the hardware, and got most of the wiring between them in place.  We are putting all of the audio equipment above the compressor so it will be easily accessible.  

# Friday

During 1st, I finished with the audio wiring, and we decided to power the project on to make sure it (the audio equipment) was all working.  Turns out, I had wired the 9v power for the mixer backwards, and we burned up a few 1A fuses fixing it.  After all the equipment was on with LEDs shining, we have the Guitar a strum--no luck.

We tried bypassing the mixer, then the compressor.  We tested the amp, and switched out audio cables before finally concluding that the problem was in the Guitar.  Luckily, we can now easily remove it.  With the guitar removed, we hit it a few times and it started working again--loose connection...

During 3rd, Jack and I opened up the Guitar and decided to strip out all of the unnecessary wires.  That meant no more volume or tone potentiometers, or capacitors, or switches.  In the end we simply soldered together the grounds from the pickups with the ground of the audio jack, then soldered together the positives from the pickups to the signal on the audio jack.  That was all there was to it.  I think that the guitar actually sounds better now that all of the unnecessary components are out of the circuit.

I spent 6th period cleaning up our work area, as things had gotten pretty messy.