As ODrive woes continue, it was time to learn about Music Theory.  The goal is to programatically simplify a song until we can play it with our current setup.  As mentioned last week, Jacob was producing several MIDI files that we should be able to play straight out of the box.  However, we want to be able to at least *attempt* to play any song.  Jack also came up with the idea of allowing people to "build" their own songs for us to play.

If we want to be able to programatically work with music, I want to learn music theory.

# A Crash Course
On Monday, Jack was nice enough to spend the period teaching me about music theory.  We've concluded that there's no generalized solution to music simplification (or in musical terms, 'reduction'), but my knowledge on music has increased.  It made me better able to talk about music and we have some starting points for reduction.  For instance, I learned that you can often drop certain notes off chords.  We did some research and saw that music21, a python library we considered using for reading MIDI files, is capable of detecting and reducing chords.  

As we were discussing music theory, Blake continued working on the ODrive and Jack worked on the Guitar UI.

# Thinking... 🤔
Tuesday was mostly brainstorming:

![Overview](https://i.imgur.com/JZgZNfR.jpg) 
![Conductor](https://i.imgur.com/Jnqm00B.jpg) 
![Pathfinding](https://i.imgur.com/DAnw09L.jpg)

# The Plan™:
By the end of Wednesday I'd created a plan.  Everything starts with a MIDI file.  
1. We parse this file and condense all channels/tracks into a single stream of MIDI messages.  
2. We turn the MIDI messages into a custom `PlayableMessage`.  This step simply allows us to fix MIDI files where `velocity=0` on a `note_on` command is used to turn off a note (rather than `note_off`, and gives us an easy platform to modify messages early on in the program.  
3. We run through the `PlayableMessage`s and process them into `Frame`s.  A `Frame` lists a group of notes to play for a certain duration.
4. For each frame, for each note, determine all the places it can be played on the Guitar.  These positions are stored as a list of `Position` objects with a `string`, `fret`, and `row`.  Open strings are accounted for if `Guitar.play_mode == Guitar.PLAY_MODE_STRUM` (they can be played from any position).  
5. 


# Implementation
The rest of the week was a mix of polishing The Plan™, ODrive issues, and starting to implement everything.  The ODrive is somehow inducing a current in the Audio cable, causing a high pitched screech through the amp whenever the ODrive is initialized.  The sound remains until the ODrive is rebooted.  We believe the entire project is acting as an antenna, sending waves at exactly 8250 Hz.  
