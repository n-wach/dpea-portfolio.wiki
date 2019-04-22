# Monday

Monday morning, I wanted to solve another problem with our MIDI synth: startup.  Unfortunately, the MIDI synth does not turn on when it receives power (from either the USB port or battery).  It only turns on after the power button is held down for approximately 3 seconds.  Initially, I thought I could simply hold down the button (or solder a wire across it), but if the button is held down, the MIDI synth does not output any audio.  

The solution, using some of my knowledge from the timing chips in my 8-bit computer at home, was to use a 555 timer to send a 3 second pulse to the power button.  I first created the circuit on a breadboard.  It consists of a monostable 555, with a C=10uF and R=330K.  This creates a pulse when the trigger pin goes high.  This pulse lasts for 3 seconds, or until the trigger pin goes low, whichever happens last.  This means that the trigger pin needs to be low (less than 1.66v) before 3 seconds, and never turn on again.  I decided I would use a capacitor to connect the trigger pin to the 5v line.  

My initial design on a breadboard, worked perfectly.  The only hitch, is that power needs to be off for around 5 seconds for the trigger capacitor to drain.  I began soldering it together during 3rd, and decided to include Jack's voltage regulator on the board.  I finished by the end of 3rd, but the voltage regulator didn't seem to be working.  During 6th, I replaced it with a new one, and packaged everything up.  Worked great.

# Tuesday

Early Tuesday, we got everything ready for our first official run with the new hardware.  I programmed in the new fret positions and banned pistons.  That was all we needed to get going.

On the first run, I bent one of the pistons because I forgot to make the initial movement "blocking" before dropping our first piston config.  We are now out of pistons.  We were able to play songs, and the MIDI synth made our performances really impressive.

Piston plate bending, alternative design planned.

I took a break from the Guitar today, instead working with Leo to rework the Magnetic Trees code.  The trees can't simply switch from one state to another. This actually creates such a powerful magnetic field that the iron shavings can fly off and be lost.  The solution is to gradually (over about 0.1 seconds) change the current using PWM.  However, this takes time, which means that the magnets cannot all be adjusted simultaneously, and the UI thread was bogged down whenever they were changing.  My solution was to use a second thread to do these gradual adjustments.  My initial solution was pretty messy--more of a proof of concept--but it worked.  

After school, before heading over to UCSB CCS, I revisited this improvement with OOP and the larger project in mind.  I created a `Tree` class, which cleanly implements gradual changes and will interface neatly with the rest of the project.

# Wednesday

On Wednesday, I continued to work on refactoring the Magnetic Trees code.  I began by creating a proper `TreeButton` widget to interface with the `Tree`s.  Next, I reduced about 500 lines of code to 150 by creating the `ForestWidget` to manage all the trees together (display+UI interaction).  The biggest challenge was positioning the trees in the forest widget.

Next, I turned to Kivy and the scenes.  There was a lot to clean up.  Mostly, it came from buttons changing color when they are pressed, and only one button being pressed at once.  I removed these features, and will implement something more graceful based on what I did for the newton's cradle.  The old implementation of the tree hardware hooks was also a big mess, and my new, objectified `Tree` implementation simplified things greatly.  After these, I began reworking the actual scenes.  However, most of their prior complexity stemmed from the aforementioned features.  

By the end of the day, I had reduced main.py from 1800 to 300 lines, created a new file, designer.py with around 200 lines, modified ramp.py to around 250 lines, and shrunk the main.kv file from 1500 to 800.  Of course, there were still several bugs, and I did not get the project working again before the end of the day, but it's close.  Should be done on Thursday. 

# Thursday

Finished Magnetic Trees

Guitar velocity AGC

# Friday

A few mods to Magnetic Trees

Project basically done!


