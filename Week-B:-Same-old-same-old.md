# Impressively adaptable
I returned to school on Tuesday to find that three of the eighteen pistons were bent and no longer worked.  We ordered new pistons, but also developed a software solution.  In the `can_play_tab` function, we blacklisted the broken pistons (returning `False` if row/string matched).  Surprisingly, the program was still able to play all the songs we threw at it!

I worked on some of the hardware, trying to get the mute pistons to hit the strings perfectly.

On Tuesday I also did some research into MIDI meta set_tempo messages, which give info about how long to wait between messages.  I refactored the MidiMessage object's time field to be in seconds, and now pay attention to the set_tempo events when processing a midi file.

# Wednesday
Pistons arrived, but we as are still waiting on proper feet, we are holding off on installation.

As I discussed simplifying songs with Jack and Jacob, I realized that my code was completely confusing.  I spent some time cleaning it up, and explaining some of the code concepts to them.

The biggest change is that `Frame`s now operate using `Note`s instead of `MidiMessage`s, and I further separated the `MidiFile` parsing logic from `Song` using a new class, `StandardizedMidiFile`.

# Thursday
On Thursday, some 3rd graders from Brandon elementary school were coming to the DPEA.  I got the Guitar and Newton's cradle set up for a demonstration, and talked with the organizers to learn what to do.

One of the 3rd graders managed to break the Newton's cradle.  If you tap the "Scoop" button twice, before the animation moves it off the screen, the scoop code is run twice, in parallel.  This means the motors move twice as far for everything, which is bad.  We go this fixed a few hours before it was set to be shipped to San Francisco.

# Friday
The Guitar is almost done!  Path finding weights are calculated using actual travel time, we drop notes when we cant play frames, and shift notes if they're off the Guitar.

Now we're transitioning to `Guitar.PLAY_MODE_STRUM`.  That means getting the mute pistons dialed in.  

