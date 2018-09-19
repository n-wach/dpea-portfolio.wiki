## Getting started
Last week we decided to completely scrap all the existing Guitar code.  It was using an inefficient and slow method of communicating over USB, all song had to be hand-transcribed into code, the code that was made was pretty hard to follow. and it was made before individual guitar strings could be muted.  Our new Guitar code would have to fix all of these downfalls.  

We'd already fixed the communication protocol, using the RS485 library I'd developed last week.  The next thing we had to solve was the dynamic generation of piston movements.  

The [MIDI file format](https://www.csie.ntu.edu.tw/~r92092/ref/midi/) stores a song as a group of tracks.  Each of these tracks has a series of instructions and an instrument which describes how to turn the instructions into audio.  For instance, if a track is for the piano, instructions might mean `press down on this piano key at this velocity` or `lift up this key after this many beats`.  Luckily, MIDI is a common form of distributing music, because the file size is so small and the music is easy to modify.  That means pretty much any song we want to play should be available.  Furthermore, several Python libraries are available for working with MIDI files.  We decided to use [mido](https://mido.readthedocs.io/en/latest/) due to its large feature set and mature documentation.

For the rest of Monday, we started using the RS485 library, and created a Callable for setting the digital values of 24 pistons.  I taught Jack some bitwise operations, so it only required 3 bytes of data to set all the pistons.  Hopefully this will be quick enough to play music in real time.  

If it isn't, we plan on implementing a buffer on the Arduino.

## -mmcu=avr5?
On Monday, we had encountered a strange issue with compiling for Arduino Mega on Jack's Pi.  Whenever he tried to compile anything, even a blank sketch, the compiler would error: `unrecognized option '-mmcu=avr5'`.  On my Pi, everything was working fine, so we used that for the rest of Monday.  On tuesday we set about fixing the issue.  

We started googling, but came up empty handed.  We weren't aware of any big differences between our images, and switching hardware didn't affect the problem.  Eventually we gave up, and just copied my image to his microSD card.  This took a while, so in the meantime we moved the Guitar project so it was closer to where we were working.  

## Hardware time!
The first thing we had to do was replace the USB communication between the raspberry pi and arduino with RS485.  This would prove to be very troublesome and take the rest of the week.  The problem was that the Guitar only had room for a Pi inserted directly into a Slushengine.  There was no room to expand and add a bridge with an RS458 port.  Luckily, Mr. harlow had developed an external board that can be plugged into the slushengine to emulate the capabilities of the bridge.

The board does two main things:
* Steps the voltage from 3.3V from the Pi's TX/RX pins, to 5V for RS485 using a voltage stepper.
* Converts the Pi's signal voltage to a differential voltage as required by the RS485 specification using a MAX489 chip.

![MAX895 pinout](https://github.com/n-wach/Portfolio/wiki/img/MAX489.png)

Anyways, we hooked up the board to the Pi, grabbed 5 volts from a pin on the Arduino and plugged in the RS485 cable.  We turned on power, spun up an instance of Python, and tried to connect.  It didn’t work.  We got out the Logic Analyzer and began working backwards to find the problem.  Eventually, we realized that our (Mr. Harlow and me) understanding of the RX/TX perspective was backwards.  The board was made assuming TX and RX were from the perspective of the Pi.  However, it turns out they were from the perspective of the Slave.  This is actually standard notation!  

![Hardware Setup](https://github.com/n-wach/Portfolio/wiki/img/GuitarHardware.jpg)

To fix the problem, we crossed the RX and TX in the cable between the Pi and RS485 board.  Unfortunately, it still didn’t work. 

We returned to the issue on Friday.  There was a second RS485 board that had been known to work.  We replaced our current one... still no luck.  We continued to debug the hardware with the logic analyzer.  In the last 10 minutes of my last period of engineering, I came to the realization that when we switched the boards, we forgot to keep the old crossed-over cable.  I switched to the correct cable and everything worked!

Next week we can finally start working on software!!










