# Junior Presentations

This week, most of 2nd period was consumed by Junior presentations.  For details on what I presented, please see [Week 15](https://github.com/n-wach/Portfolio/wiki/Week-15:-Junior-Presentations).

# Monday

On Monday I fixed some minor bugs with the integration between GUI and Conductor.  I am keeping things still pretty hacky because we plan on doing a proper recode/unification soon.

I also modified the pathfinding code.  In cases where it cannot pathfind from `start_node` to `end_node`, it removed the last node, reconnects all of the last `FretNodes` to the `end_node` and tries pathing again.  Running this on Twinkle Twinkle produced some very interesting results.  We could reach node 20 out of 32, but not 21.  However if we started at node 10, we could reach 32. 

# Tuesday

On Tuesday, I wanted to review the conditions under which FretNodes are created and make sure that they guarantee a path.

`FretNodes` are created under the following conditions:

If no notes are being played, create a `FretNode` for every fret on the Guitar.

Otherwise for each tabulation we can play, create a `FretNode` for that fret.  **It's important to note that a tabulation is only playable if its fret is also one of the previous frame's fret nodes.**

In theory this should work and allow us to play anything...

# Wednesday

However, as I realized on Monday, there was a problem with the implementation.  Look at the image below:

![](https://i.imgur.com/hkXwAFZ.png)

For the two middle notes, they're connected.  That means the algorithm does not insert an "empty" note, which prevents the Guitar from moving without deleting the second note.  Because there could have been rare cases where, due to future notes and where they physically are on the guitar, the note wouldn't be deleted by the chord simplifier.  Then, a sequence of notes could be impossible to generate FretNodes for, and therefore impossible to play.  

The solution is to create an "empty frame" (a frame with no notes) whenever there is moment with no "sustained notes".  This is true between all the notes in the previous frame.

After adding this the `frame_message` logic, we were able to play all of our songs, including Twinkle Twinkle star!

# Thursday

Now that we can play anything, I wanted to address an issue people had been commenting on for a while.  Sometimes the Guitar would pathfind sub-optimally.  For instance, we may be moving between frets 1 and 5 to play notes that can all be played on fret 1.  

To debug this, I added a print statement to the `add_edge` method of `FretNode`.  This method takes another `FretNode` and creates an edge between the two in the `Song.graph` and sets `weight` equal to the cube of the time it takes to move the motor according to `Guitar.TIMING_DATA`, which is read from `timing_data.json` on startup.

This made me realize that out timing data was completely whack.  For one thing, the `json` file still had an 12x12 array from the days before I removed frets 11 from the code.  This meant that each movement would be evaluated as if the source and destination frets were off by one.  This wouldn't be too catastrophic on it's own.  Moving from fret 4 to 4 would still 0.  And 4 -> 7 is basically proportional to 5 -> 8

However, for some reason, every row of the fret data was the same.  This was obviously a mistake, so I looked at the calibration code I'd used to create it.  

In the code, I pregenerated the 2d array as follows:
```python
timing_data = [[0] * 12] * 12
```
This was a mistake I've made several times in the past.  When you use `*` on an array, it doesn't clone it.  It simply copies the reference.  This means that `timing_data[a] is timing_data[b] for all a and b in [0,11]`.  So if I set `timing_data[1][2] = 5`, `timing_data[4][2] == 5`.

This was an easy fix:
```python
timing_data = [([0] * 12) for _ in range(12)]
```

I reran calibration after resizing the array.

After it finished, songs were drastically improved.  Unsurprisingly, having correct timing data made a **huge** difference and reduced our movement by a lot.

# Friday

Today I went through some old songs with Jacob.  These were songs we'd assumed were lost causes (either could not path or sounded terrible) and stopped pursuing.  However, with the recent improvements, the majority of these songs now worked great.  

__Eye of the Tiger__ has now become one of our favorites.  It plays lots of chords and is capable of playing accompaniment AND melody at once!

Next week, I want to try to improve pathfinding weighing by subtracting delays that are unavoidable.  That way, motor movement is better aligned with natural pauses in the song.
