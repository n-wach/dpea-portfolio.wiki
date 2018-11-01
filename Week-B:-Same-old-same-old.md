# Impressively adaptable
I returned to school on Tuesday to find that three of the eighteen pistons were bent and no longer worked.  We ordered new pistons, but also developed a software solution.  In the `can_play_tab` function, we blacklisted the broken pistons (returning `False` if row/string matched).  Surprisingly, the program was still able to play all the songs we threw at it!

I worked on some of the hardware, trying to get the mute pistons to hit the strings perfectly.

# Wednesday
Pistons arrived, but we as are still waiting on proper feet, we are holding off on installation.

As I discussed simplifying songs with Jack and Jacob, I realized that my code was completely confusing.  I spent some time cleaning it up, and explaining some of the code concepts to them.

The biggest change is that `Frame`s now operate using `Note`s instead of `MidiMessage`s, and I further separated the `MidiFile` parsing logic from `Song` using a new class, `StandardizedMidiFile`.

