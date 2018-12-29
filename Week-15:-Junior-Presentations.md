# Google Slides Presentation for Juniors

## RS-485
* Method  of communicating over long distances
* Single master, multiple slave
* Used in carousel of physics which was entirely Arduino
* Now we predominantly use Raspberry Pi, but Arduino still very useful
  * Guitar
  * One calorie workout
  * Bernoulli
* I made a python library that can call functions on Arduino: 

```python
# In Python,
from SerialMaster import Arduino

a = Arduino(15)

out = a.halve("Hello World",
   format_out=FORMAT_STRING))

print(out)  # prints "Hello"
```

```C
// On Arduino,
#include "SerialSlave.h"

void setup() {
    SerialSlave.open(15, 9600, 40)
}

Callable callables[] = {
    {"halve", halveData),
};

void halveData(byte len, byte* data) {
    returns(len / 2, data)
}
```


## Guitar

* Started because it needed Arduino over RS-485 to control 24 digital pins for pistons
* Variety of disciplines
  * Electrical
  * Hardware
  * Software
* Required additional knowledge
  * Music Theory
  * Guitars

### Electrical
* RS-485
  * Custom board, wires
  * Lots of debugging
  * Reading data sheets, electrical diagrams
* Rewiring
  * Organized and replaced wiring
  * Gave team an understanding of all the wiring in the project
* ODrive noise problem

### Hardware
* Mute piston design and implementation
* Design suggestions
* Pneumatic tube pistons
* ODrive
* Silencing device

### Software

![](https://i.imgur.com/VRZm6XI.png)

* MIDI Standardizer turns a MIDI file into a standard format that we can easily parse
  * Makes volume -> 0 into note_off
  * Also provides utilities to shift all messages up and down octaves, and can dynamically shift individual notes to fit entire song between two notes
    * Useful as Guitar can't play any note and we can't deal with the entire song anywhere else
* Framing by duration
  * Creates a list of which notes are on at any given time by parsing MIDI messages
* We take each frame and figure out where we can play it on the Guitar
  * Frames where no notes are down can be played anywhere
  * New locations can't have moved from the previous frames possible locations
  * If we can't play it anywhere, we hand it off to music21 which does some chord analysis that we use to remove a note
* Fret-Nodes and Pathfinding:
  * We take all the possible positions we just generated and make them `node`s in a big `networkx` `Graph`
  * We connect adjacent nodes with an `edge` weighted according to the time it takes for the motor to move between their positions
  * We ask `networkx` to find the path from start to end of the song minimizing this `weight`
* Play
  * We simply go node by node through the path that was just found
  * For each node:
    * Move motor using ODriveEase library developed by another student (Blake Lazarine)
    * Set pistons using Arduino and RS-485 library

### Other stuff
* Had to learn about music theory
* Hardware issues have forced me to develop a good understanding of how Guitars work
* Both my partners have been a big help in these regards

## Newton's Cradle
* Made a new GUI (Graphical User Interface)
* Reprogrammed hardware flow in an attempt to speed it up
* Still needs work, but great improvement and very good learning experience
  * Kivy
  * Stepper.py and other `pidev` commons I'd had the fortune of never touching before


