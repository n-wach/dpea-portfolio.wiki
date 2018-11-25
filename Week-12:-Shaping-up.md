# Monday

On Monday, Jack finished his `Guitar.simplify` function.  It does much more than I was expecting, performing 4 different types of simplification on all the notes except for the highest one:
1. Remove duplicate notes (TODO: assert all notes are unique when adding to frame)
2. Move notes into same octave if possible
3. Remove notes that `music21` can't identify as part of a common `Chord`.
4. Use remove Chord steps in the order of [6, 2, 4, 7, 3, 5, 1] (least to most important musically)

We integrated his function into `Conductor`, and everything worked beautifully.  

Over the weekend, I discovered that Windows has a built-in MIDI Synth.  I created `Song.play` to combine `Song.path` and some of the play logic.  `Song.play` can now take one of two optional parameters:
* `mirror_to=` sends all Guitar notes to a MIDI device in addition to playing on the provided Guitar
* `send_to=` sends all Guitar notes to a MIDI device, and doesn't play on the Guitar

This, coupled with `Guitar`'s `emulate_hardware=True`, is really powerful.  We can now test how songs will sound without needing the physical Guitar.  This means no calibration, and we can work on the Guitar pathfinding from home!  Although we are nearly done with the pathfinding stuff, being able rapidly test the UI and other functionality is super useful.  Because we also plan on playing MIDI (notes and instruments that the Guitar can't play) through the Raspberry Pi, it was good to test this out.

The next step with the MIDI streaming will be to remember notes we drop, and have the option to play them during playback in parallel with notes we're sending to the Guitar.

After school on Monday, I worked with Mr. Shaeer to figure out what to do about the Mute Pistons.  He wanted me to show him that the concept works when we're playing on one fret.

# Tuesday

Jacob was able to make a very simple MIDI file with 3 chords all in fret 9 today.  I fine tuned the Mute Pistons today, and had another discussion with Mr. Shaeer.  We think the concept will work, but we need to move the pistons to the end, where the height of the strings does not vary.  Initial testing shows that the material is still capable of muting the strings, and produces very little vibration when retracting.

On problem with the proposed solution is that the pistons will be in the way of anyone trying to strum the strings.  One idea I had was to drill holes in the Guitar and have the pistons fire up from below.  After talking with Mr. Harlow, it seems that this is a viable solution, as this part of the Guitar is all wood, with no electronics that would have to move. 

Seeing as the project is about to enter another stage of hardware/design (and now that the physical Guitar is no longer necessary for UI development), I'm starting to think about what other projects I can pivot towards.  I might try to cleanup some of our hardware code, or make a new UI for the Newton's Cradle.  

I left for New York Wednesday morning, thus unable to work for the rest of the week.