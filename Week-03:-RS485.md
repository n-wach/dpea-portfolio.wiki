## RS485 Library

I spent most of this week working on a library to allow a Raspberry Pi to communicate with up to 255 Arduinos over RS-485.  I would be adopting the protocol used in the DPEA Carousel of Physics.  In the original project, there was a single Arduino SerialMaster that controlled 15 Arduino SerialSlaves.  Each of these SerialSlaves was connected to 3-5 more Arduinos.  I was able to get an RPi to communicate with an Arduino with RS485 last week, so I began rewriting the SerialMaster portion of the library in Python, without altering the code in SerialSlave on the Arduino.  

Translating this code into Python was tricky.  Both sending and receiving on the previous SerialMaster used interrupts and a complicated state system to determine what to send/expect next.  The program seemed to work well on the Arduino, but directly copying the code would make things unnecessarily complicated on the Pi.  Originally I planned on sending and receiving using a seperate python thread (so I could keep the same state system).  However, as I learned more about the protocol (like that only one packet can be sent at a time) I realized that this was both unnecessary and a terrible idea.

By the end of Wednesday, I had made a Python class called `SerialMaster`.  `SerialMaster` can send and receive packets over a port on the RPi.  To test this code, I send stuff over `Serial` from the Arduino.  Because USB and RS-485 operate on different ports, I can upload code and receive debug info over USB while also sending commands in Python over RS-485.  

On Thursday, I began writing some code on the Arduino to make a map between command byte value and function to call.  I created the following type definitions:

```C++
typedef void Func(byte dataLength, byte dataArray[]);
typedef struct callable {
  const char * shortName; //must be <= 16 characters
  Func * call;
} Callable;
```

I also created a 2 arrays of these `Callable` structs.  One for internal commands and one for user-defined commands.  Internal commands includes things such as `get_num_calls` which returns how many Callables are defined, and `get_nth_call` which returns the name of a callable in the array.  I created a bunch of `returns(...)` functions which act as a way of returning data from the Arduino.

On Friday, I created the Python class `Arduino`.  It acts as a wrapper to the `SerialMaster`.  When constructed, it establishes a connection with the Arduino by collecting the names and command byte values for all defined `Callable`s using the internal functions I defined on Thursday.  These `Callable`s are added to the Arduino object using `setattr`.  This allows you to write incredibly simple code.  For instance, the following code will set pin 16 to the value of pin 12: 

```python3
from SerialMaster import SerialMaster, Arduino

arduino = Arduino(SerialMaster(), 15) # 15 is address defined on Arduino

# many built in arduino functions are already defined as internal callables in SerialSlave on the arduino
arduino.set_pin_mode([12, 0]) # set pin 12 to INPUT
arduino.set_pin_mode([16, 1]) # set pin 16 to OUTPUT

value = arduino.digital_read(12, format_out=FORMAT_BYTE) # we want to get a single value; without format_out it would return a list with a single element

arduino.digital_write([16, value]) 

```

I think this this is pretty intuitive, and I'm pretty proud of it.

Below are some excerpts of the README in the RPi_RS485_AMIB repo.

## Setup and testing a connection:

`#include "SerialSlave.h"` in your Arduino project

`#define ADDRESS XX` to a unique address for your Arduino

In `setup`, add `serialSlave.open(9600, ADDRESS, 40)`

Add the following:

```C++
//Required by SerialSlave:
Callable callables[] = {
    //Your callables here
    //Format:
    //{"short_name", functionToRunOnArduino},
};

//Required by SerialSlave:
byte numberOfExternalCallables = sizeof(callables) / sizeof(Callable);
```

Connect the Arduino MIB to the RPi with an RS485 cable.  The RPi should be using rev3 of the RPi-Slush connector or newer.

Now in Python:

```python3
from SerialMaster import SerialMaster, Arduino

# create connection
arduino = Arduino(SerialMaster(), ADDRESS)

# test connection
print(arduino.echo("Hello World!", format_out=FORMAT_STRING))
```

## A bit about the Protocol:

All packets can contain at most 16 bytes of extra data.  For any given packet sent from the RPi:
 * Send to Arduino with a specific address
 * Wait up to 100ms for a response
 * If no response received, send again
 * If response received requesting retransmission, send again
 * If successful response received, collect data, check checksum, and return
 * A packet will be sent 3 times before giving up


## Creating your own Callable:

Create a function of the type `void myFunction(byte dataLength, byte *data){...}`.  

Create a new Callable in callables.  Make sure your short name is no more than 16 characters long.  For instance:

```C++
Callable callables[] = {
    //Your callables here
    //Format:
    //{"short_name", functionToRunOnArduino},
    {"my_function", myFunction),
};
```
You may have to declare your function before adding it to the array if you define it after the array.  This can be done succinctly using `Func myFunction;`.  

## Doing stuff with your Callable:

Callables **MUST** return within 100ms.  Ideally, they should return in under 20ms.  You can `digitalWrite`, `pinMode`, `digitalRead`, etc.  Because Callables are called from an interrupt routine, they can't use `delay` or other interrupt-dependent functions.  If you want to do interrupt-based stuff or expect it to take more than ~20ms, have code running in `loop` dependent on some global variables.  You can change global variables from inside your Callable.

Data will be passed from the RPi to your function as an array with a given length.  Even if 1 or no parameters are expected, your function must accept a `byte` and `byte *` as parameters.

All functions must be `void`.  To return something to the RPi, use `returns(...)`.  This sets what data will be sent back to the RPi when your function finishes.  There are several possible arguments for `returns(...)`:

```C++
void returns(const char *string); //Returns a string (no more than 16 chars)
void returns(byte dataLength, byte *dataArray); //Returns an array of data (no more than 16 bytes)
void returns(byte value); //Returns a single byte;
```

More will be added as necessary.

Because packets can be sent up to 3 times, it is important that your code not rely on the number of times it is called.  For instance, it would be a bad idea to have a function toggle a pin.  It would be better to keep track of the pin value on the RPi and send commands that set it.  See below for handling situations where function calls fail all 3 times.

Of course, if you are following this guide and getting any failed function calls, something is probably amiss.  This library has been in production for dozens of hours and has encountered no failed calls.

## RPi side:

Python will automatically connect to the Arduino device at the given address.  The same SerialMaster instance should be passed to all Arduino objects.

After connecting to the device, Python will get the names of every `Callable` declared in `callables`.  It will add these functions to your Arduino instance. You can call these functions as you would call any other function, although only one command can be sent and received at a time.

To help you send and receive different types of data, you can specify a `format_out` as one of the following:
 * `FORMAT_BYTE` - single value (0-255) as a python `int`
 * `FORMAT_LIST` - array of up to 16 values (0-255) as a python `list` of `int`s
 * `FORMAT_STRING` - string of up to 16 chars as a python `str` 

More will be added as necessary.

If a function fails all 3 times, `Arduino.serial.status` will be set to `MASTER_STATUS_SENDING_COMMAND_FAILED (4)` and the call will return -1.

# Guitar

Next week, I will be working to teach Jack Pearson my library.  The DPEA Guitar project was built with an old, and inefficient communication library over USB.  We want to completely scrap the code to use the new library.

