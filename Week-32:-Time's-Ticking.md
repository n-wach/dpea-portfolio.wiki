# Monday

On Monday, Jacob started going through all of the songs for the Guitar.  We want to begin to narrow down the list, and fine tune everything.  Then he'll begin to find album art, and fill out our `songs.json` file with more information.

I took the time to wire up the 3 wires for an ODrive, 60" long.  I also wired in on of the power resistors.  This was for the Music Box.

# Tuesday

By Tuesday, the Music Box's new electronic panels were finished.  I spent the first few periods tapping the holes, and screwing in a few of the components.  I had to laser cut a few carrier plates--one for the ODrive, and one for the Raspberry Pi.  I found these in `CommonParts`, and was able to cut them out of the old Electronic Plates to save material.  Additionally, I cut out a AMIB carrier plate, but this proved unnecessary.

By the end of the day, one of the two plates was finished, and the second was nearly done.

# Wednesday

On Wednesday, Jack showed his new approach to coloring Tracks on the Music Box.  A hue corresponds to an instrument, and saturation corresponds to a note.  Unfortunately, this means the existing method of setting the LED colors will not work.  I modified the Arduino code to take a hue and saturation in the `set_track` `Callable`.  This doesn't conflict with the method of dimming by switching the HSV color's Value.  

By the end of the day, the LED strip was synchronized with Jack's GUI again.  During 3rd, I installed the Amplifier into the Music Box Project.  All of the parts were ready, I just had to grab some velcro and wood screws to finish the installation.  

# Thursday

On Thursday, Jack and I scrounged up some 1" 80-20 pieces, and taped together a makeshift frame for a cover over the Guitar. However, the cover was the perfect height to block the interesting parts of the Guitar.  We think we came up with a solution.  We will bend pieces of acrylic into 90* strips, then use those in place of the 80-20 that's blocking the view.  These pieces should be somewhat transparent--significantly more than the 80-20.  

We've talked to Mr. Harlow and Mr. Shaeer, and this plan should work.  However, Mr. Shaeer wanted us to also cover the rest of the Guitar.  He says that kids would easily injure themselves or worse: break the strings.  He advocated for a cover completely over the Guitar.  However, we believed that this was a bit overkill.  Jack and I believe we can get away with using the screw holes in the bridge to hold an acrylic plate over the strings.  We might need some side panels, but it will be very minimal.  

# Friday

We should be able to get working on the cover next week.  For Friday, the thicker piston plate arrived.  We began transferring the pistons over.  During this process, we decided to remake the rubber cylinders that dampen the sound of the pistons when they retract. 

We started be experimenting with sorbothane and other various rubbers we could find.  Eventually, we settled back on the material of the original dampeners, which we found a cylinder of in the Guitar's box.  The current dampeners were cut from this with a knife, then flattened on a lathe.  We, however, wanted to save time and be more precise.  We decided to use a laser cutter to cut up the cylinder.

It took several attempts to get working, but we eventually were able to cut the material into 30 or so slices.  Then, we made a rig to hold them in place while the laser cut a hole in their center.  We are letting them soak in alcohol to clean over the weekend.  Hopefully they'll work on Monday.
