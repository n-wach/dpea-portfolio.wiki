# Monday

On Monday, we finally finished rebuilding the Guitar after our modifications from two weeks ago.  We are playing songs on it, and it sounds noticeably better now that it uses both pickups.  We are also glad that our knobs are hidden and we don't have to worry about them being adjusted during testing.  I velcroed the compressor to the bottom of the project, as our audio-out port is now on the back (bottom) of the Guitar.  We have room to add in the MIDI synth and audio mixers here if we end up moving down that path.

We are having some trouble getting the pistons to line up with the fretboard.  We may have reassembled the guitar incorrectly, because the pistons are really high near the body and really close to the strings at the headstock.  Another possibility is that our truss rod needs adjusting and somehow came out of alignment?  We'll experiment tomorrow.

# Tuesday

On Tuesday we attempted to adjust the truss rod.  However, the last time we adjusted it, we'd ended up stripping the socket (we suspect it was metric and we used imperial). During our efforts, we pulled up on the socket, and it sprung out, peeling the fretboard partially off of the guitar.  After trying to adjust the rod more, we decided it was a lost effort and peeled the fretboard the rest of the way off the guitar.  The truss rod came out easily and we saw that we had severely bent and twisted it.  Research revealed that you should only rotate a truss rod about an 8th of a turn.  We had turned it around 2-3 full turns... Oops.

By the end of the day, we had ordered a new truss rod for our Guitar.  Hopefully we can get it put back together soon.

![](https://img1.stewmac.com/product/images/58848/StewMac_Red_Low_Profile_Truss_Rod.jpg)

# Gone for the rest of the week

Went on a trip for the rest of the week.  On one of the plane flights, I managed to finish adding subfrets to the code and fixed a few bugs.  For instance, we can now play Eye of the Tiger again!  Songs like Despacito sound much better, too.  I also experimented with adding a 4th row of pistons to our Guitar.  It reduces the amount our motor has to move by around 1/2, which is a big deal!

Subfrets are implemented as follows. Upon creation, a Guitar object generates a list of possible HardwareStates. A HardwareState is just a motor position that is given a base fret (fret of pistons in row 0) and a list of pistons it can/cannot play.  It may also specify a cost associated with using the HardwareState, which is added to the Graph prior to pathfinding.  

After implementing HardwareState, I performed a test:
```python
g = Guitar(emulate_hardware=True)
for s in g.states:
    print(all(s.notes.count(n) == 1 for n in s.notes)
```

This program printed only True.  This means that for any set of 3 adjacent frets, there is only 1 play of playing a MIDI note!  Furthermore, this is true for all sets of 4 rows too.  This discovery is huge and allowed me to drastically reduce the complexity of some of the other pathfinding algorithms, which noticeably improved tabulation speed (about 60% faster).

