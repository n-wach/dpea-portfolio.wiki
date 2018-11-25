## Getting situated
The first task Jack and I faced was figuring out which of the 60+ pins on the Arduino were wired to which pistons.  I added a small set_pin Callable to the Arduino and wrote a python script on the Pi to toggle a given pin.  From there, we started testing pins.  The pistons coming directly off of the Arduino board were easy to identify--they were clearly labeled on the PCB and schematics.  However, due to a lack of space on the AMIB, we have to use two expansion cables, each carrying 8 pins to another board for more piston-adapters.  The pins controlling these expansion cables were a little harder to find.  We were able to get all but 3 of the pistons figured out pretty quickly.  However, the schematics showed the remaining pistons to be controlled by Analog pins coming off the Arduino.  At first we didn't think this was right, but after some internet research, it turns out you can use analog pins as digital pins--we just had to figure out which digital pin corresponded to the analog pin.  A simple `Serial.println("Pin A8: " + A8);` did the trick, and all 20 pistons were mapped to their pins.

We had one last piece of hardware to figure out on the Guitar: the stepper motor.  Luckily, other students, namely Dylan and Nathaniel were able to guide me through getting the stepper initialized and moving.  I spent the rest of Monday adding the stepper motor to the Guitar, and figuring out how many steps it had to travel to reach each fret.  It felt like a very productive day.

## Baby steps
Tuesday involved a series of small steps towards our goal of playing any MIDI file.  As a proof of concept and to test hardware speed, I created some logic to play notes on a single fret from a character (E,F,C,B,etc.), and defined these notes by hand with the help of the DPEA's master guitarist Jack Pearson.  Then I hard-coded in a string with the notes in Twinkle Twinkle Little Star, and had the guitar play them.  To everyone's surprise it was pretty clearly recognizable!  We had some fun lowering the duration of the notes and got it to play very quickly.  We no longer worry that piston speed will be an issue.

The rest of the day was far less interesting.  I added a class representative of a note on the guitar, and made a function to generate every possible way to play it.  I talked with Paul and Matthew to brainstorm how to choose which of these so called `positions` the guitar should play when trying to play a song.  It's looking to be a pretty complex problem.

## Autotune and a recursive function
Today Wade was in class and together we attached an aux cable to the guitar and amp, and he showed me that the guitar can tune itself!  I thought that was pretty neat, and want to ask Mr. Harlow if we can add some hardware to start the auto-tune process from the software.  

Next I turned back towards the problem of dynamic playing.  Here's my approach:
1. Receive all notes to play from MIDI file
2. Organize these notes into "frames" with a duration, during which no notes change
3. Process these "frames" to generate all the ways we can play the required notes - Note that it is possible for there to be no way to play the notes (opposite ends of the guitar) or several (only one note like E3)
4. In cases where there is no way to play the notes, somehow determine which to drop so it is possible
5. Now that there is a list of "frames" to play in a set order and multiple ways to play each frame, use a pathfinding algorithm to determine how each should be played - weighing the distances by fret distance, "importance" of quick transition time and whether or not certain notes can be interrupted between frames
6. After an optimum path has been found, play it!

On Wednesday I finished implementing steps 1, 2, and 3.  Step 3 was tricky, and I ended up implementing a recursive function to generate all the ways I can make a subset selecting 1 item from each array in an ragged, 2d array with unknown length (See: https://en.wikipedia.org/wiki/Axiom_of_choice).

I skipped steps 4 and 5, and had the guitar play the first possible subset for each frame as it moved through the song.  However the song sounded terrible.  After class, I realized this was because I forgot to have the guitar move to the correct fret when it went to play an array of positions.

## Improvements
A MIDI file consists of a list of messages.  Each message has a command, note, velocity and time.  As I read these frames, I keep track of the notes that are held down whenever a message has a non-zero time.  These groups of messages and their respective duration are refereed to as a "frame".  However, I did not realize the following:

> There is a special case if the velocity is set to zero. The NOTE ON message then has the same meaning as a NOTE OFF message, switching the note off.

Anyways, this caused some confusion as some MIDI files only have `note_on` commands, and my program quickly jammed up.  I addressed this issue and got twinkle-twinkle little star to "play".  Although, I still hadn't added features 4 and 5 so the notes were very choppy.  There were also some issues with how I was creating "frames".  I put in a temporary fix and will address the issue at a later date.  

## Friday
On Friday I cleaned up a lot of the frame generation code.  I forced held-notes to continue uninterrupted across frames.  This unfortunately made several frames impossible to play so for the moment my code will skip any unplayable frame (I plan on determining which to discard at a later date).  

I was able to play Twinkle Twinkle little star pretty well now, and proper path finding is getting closer and closer to a reality.  I want to be sure the code is going to be clean enough for that.  When we have to drop a note I might assign a weight to each note for use with pathfinding and based on some music theory—-we’ll see. 

On Friday Jack and I were also got to show our progress to Mr. Shaeer.  He wants us to demonstrate an ability to play chords (rather than notes) while a person strums the strings.  Playing generic chords will be a little hard to add to my current code base.  I’ll need to add positions for the notes when there are no pistons down a string and add the muting pistons.  I think I want to separate the user-play mode from the hammer/release, self-playing mode, they’re just too different.  I will see if this is necessary as my current framework continues to mature.  

We also shared two ideas with Mr. Shaeer—-adding a microphone to hardware so we can tell when a user strums the guitar (we may want to wait for a strum before changing the chords as opposed to a fixed amount of time), and adding a piston or some way of starting the autotuning process.  

Next week I will continue to work on the guitar framework, this time focusing on the ability to play chords.  






