# New tech
On Monday I brought some TPU filament from home, with the hope that it might be a alternative to the rubber tubing used to hammer strings at the moment.  The tubing is hard to cut consistently, and can fall off.  Although initial testing seems to show that the TPU will be too hard, we suspect that reducing infill and wall thicknesses might make it viable.  

I also talked to Mr. Harlow and Blake about installing the odrive, and Blake has begun testing the new motor.  

Lastly, Jack and I programmed in a simple sequence of chords.  This revealed several issues with the mute bar:
* It makes noise on the strings when it goes down
* It makes noise on the strings when it goes up
* It affects all strings
These problems were addressed on Tuesday.

# Noisy muting
To try to resolve the problem of the mute bar making te strings vibrate, Jack and I added washers to either side to raise the bar.  We got it so that the bar ended perfectly on the strings and produced very little noise.  Unfortunately, we realized this wouldnt work.  As the strings were pushed down in different frets, the angle they made would change.  This means that the mute bar would have to be at different heights for each fret.  This was impossible with our current setup.

So, we decided to talk to Mr. Shaeer about muting.  He suggested using an rubber meant for dampening audio.  I attached a small square to one part of the mute bar, and changed the amount of washers we were using.  After testing, I concluded that the material is capable of silently muting any string pressed in any fret.

Also, Blake got the new ODrive motor working outside of the Guitar, and it is incredibly fast.  It will be able to move from one side of the guitar to the other in a tenth of a second--at that speed I might not even have to drop notes due to round-trip transit time!

# The ODrive
On Wednesday I learned that Callahan would be working on the mute bar.  I know he'll get it designed/manufactured/working beautifully, so have transitioned focus to installing the ODrive.  We had to make room for a pretty sizeable circuit board.  I removed almost all the wiring in the Guitar and took out the slushengine and 12v power supply.  I got rid of a lot of dirt and dust that had accumulated, and started rewiring.  The wire situation has drastically improved.  Without the slushengine, I had to modify the RS485 connector to integrate directly into the Raspberry Pi.  This was pretty easy after I found some reference sheets.

# More testing
ODrive is looking great.  We talked to the hardware group and Ethen Whetter will be making the board for the odrive, and a rack for the 12v power supply.  I worked with Jack on some of the GUI code.