This is an overview of everything I've done as a senior in the Dos Pueblos Engineering Academy.  For specifics, please read the individual entries for each week--many will be linked here as their content is mentioned.

***

# Library for communicating between Raspberry Pi and Arduino

At the start of the year, I worked to develop a fast, intuitive, and versatile mechanism to communicate between a Raspberry Pi and an Arduino.  Communicating between these two boards is a really common problem in our projects, and there was a variety of different solutions out there.  Unfortunately, all of them were implemented differently, were difficult to use, and tailored for use with a specific project.  

## RS-485

RS-485 is widely used in industry for long-distance, high frequency communication.  RS-485 is consists of 4 wires: RX+, RX-, TX+, TX-.  The specification describes how to twist these wires together, and the voltages to use.  It is used for serial communication and does not describe any sort of communication protocol.  Any number of devices can be attached to a single RS-485 line.

The academy already used RS-485 to communicate between Arduinos using their Arduino Multi-Interface Boards (AMIBs) in the Carousel of Physics, and a board for a Raspberry Pi (RPi MIB) had been created to connect one of the Raspberry Pi's UART ports to a RS-485 port.  I was tasked with creating a system that would communicate across RS-485 and connect Arduinos to a Raspberry Pi.  The resulting system treats the Raspberry Pi and the Master, and the Arduinos as its Slaves.  Slaves cannot talk unless they've been talked to, in which case they respond with data, with no data, or with a command repeat request.

## Original SerialSlave

For the low level Arduino implementation, I mostly reused the code from the Carousel of Physics.  This code listened on the RS-485 Port for incoming packets.  Each Arduino had its own Address, and ignored messages unless they were sent to its Address.  

Everything starts with a Master to Slave Command Packet:

|1 byte|1 byte|1 byte       | 1 byte | 1 byte     |data length bytes|1 byte  |
|------|------|-------------|--------|------------|-----------------|--------|
|0xAA  |0x55  |slave address|command |data length |data             |checksum|

The slave can respond with either a Slave to Master with Data Packet:

|1 byte|1 byte|1 byte     |data length bytes|1 byte  |
|------|------|-----------|-----------------|--------|
| 0xAC | 0xAC |data length|data             |checksum|

or a Slave to Master No Data Packet:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |

If some part of the transmission fails (such as an invalid checksum), the slave may send a Slave to Master Resend Request:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |


## Modified SerialSlave

The old method of adding "commands" to your Arduino was modifying a switch statement in `processCommandFromMaster(byte commandByteFromMaster, byte dataLengthFromMaster, byte dataArrayFromMaster[])`.  Each case had to call either `respondToCommandSendingNoData()` or `respondToCommandSendingWithData(byte dataLength, byte data[])`.  This was a poor system that required users to dig deep into the low level communication library.

### Callables

The first improvement was the addition of the `Callable`:

```C
typedef void Func(byte dataLength, byte dataArray[]);
typedef struct callable {
  const char * shortName;
  Func * call;
} Callable;
```

`SerialSlave` requires two arrays of `Callables`.  One is stored internally as `internalCallables`.  The other is specified externally by the user as `callables`.  These are effectively concatenated into one array.  

`processCommandFromMaster` was changed so that the command byte specified which `Callable` to call with the data from master.  

Here is the current list of internal `Callables`:

```C
Callable internalCallables[] = {
  {"num_calls", numberOfCallables}, //returns number of callables
  {"get_nth_call", getNthCallable}, //returns shortName of nth callable
  {"echo", echo}, //for testing; sends back received data
  {"pin_mode", _pinMode},
  {"digital_write", _digitalWrite},
  {"digital_read", _digitalRead},
  {"analog_read", _analogRead},
  {"analog_write", _analogWrite},
};
```

### Returns

The next improvement was to simplify the act of returning data to the master.  I created a series of `returns(...)` commands.  These set a global `boolean returnWithData` to `true`, then set the global `byte[] returnData` and `byte returnLength`.  Only functions that want to return data call `returns(...)`.  After calling the `Callable`, `processCommandFromMaster` checks `returnWithData`.  If `true`, it responds with `returnData`.  

I added several `returns(...)` functions:
```C
void returns(const char* string); //returns("hello");
void returns(byte v); //returns(1);
void returns(byte dataLength, data *dataArray); //returns(dataLength, data); as in echo
```

A `Callable` can now easily respond to the master if desired.

For example, to create a `Callable` that multiplies a number by 3 and returns it:

```
#include <SoftwareSerial.h>

void setup() {
  serialSlave.open(115200, 12, 40);
}

void loop() {

}

Callable callables[] = {
  {"triple", myFunc}
}

byte numberOfExternalCallables = sizeof(callables) / sizeof(Callable); //required

void myFunc(byte dataLength, byte *data) {
  byte i = data[0];
  returns(i * 3);
}
```

## SerialMaster

**Remember: Before using the serial port on the Raspberry Pi, you must prevent raspbian from using it.  Run `sudo raspi-config`, go to `advanced options -> serial`, disable it, and reboot.**

I created a python module capable to be able to work with the Arduinos on a Raspberry Pi.  At the heart of the module is the `SerialMaster` class.  This is basically a wrapper to a `pyserial.Serial` object listening to `/dev/ttyS0`.  

`SerialMaster` provides `send_command_to_slave(slave_address, command, command_data)`.  This sends a command packet to `slave_address` with the specified `command` and `command_data`.  This function waits for a response packet from the slave.  If it receives one with data, that data is returned.  If it receives no response, or a resend request, it resends the command (up to 3 times before returning `-1`).

The next layer of abstraction is the `Callable` class.  This class remembers an address and a command byte.  It has a `call` function which takes data and a `format_out`.  This formats `data` into a list for `send_command_to_slave`, and formats the response data into a string, list, or single byte.

The final layer of abstraction is the `Arduino` class.  This class is constructed with a reference to a `SerialMaster` and an address.  When it is initialized, it utilizes the `internalCallables` `num_callables` and `get_nth_callable` to give itself new attributes corresponding to the `shortName` of each `Callable`, and tied to a `Callable.call` with the correct `command`.

This is super powerful.  To use the `Callable` that multiplies numbers by 3, all you would have to write is:

```python3
from SerialMaster import SerialMaster, Arduino 

address = 12
my_arduino = Arduino(SerialMaster(baud=115200), address)

print(my_arduino.my_func(13)) # prints 39
```

If you have multiple Arduino objects, you should pass the same `SerialMaster` to all of them.

The library and hardware comfortably supports baud rates up to 115200, and has been used in several projects since the beginning of the year including the Air Guitar, Digital Music Box, and Gumball Machine.

For more (mostly up-to-date) information, see [Week 03: RS485](https://github.com/n-wach/Portfolio/wiki/Week-03:-RS485).

***

# Air Guitar

I worked on the Air Guitar with Jack Pearson and Jacob Dorny.

The project underwent a profound transformation through the year.  Here is a general outline of the changes we made to the Guitar.  The current state of the Guitar, at least in regards to changes made by my team, will be described below.

* Initial Mechanical Changes

* Capable of playing basic MIDI files

* Capable of simplifying complex MIDI files

* 

## Hardware

### ODrive

### Pneumatics

### Linear Slider

### Electrical

### Guitar Modifications

### Casing

## Software

### Overview

### Arduino

### hardware.py

#### MIDI Device

#### Hardware States

#### Guitar

### composer.py

#### Standardized MIDI

#### Simplifier

#### Frame

#### Framer

#### Tabulation

#### Tabulator

#### Song

### conductor.py

#### Conductor

#### Path Node

#### Song Cache

### GUI

***

# Newton's Cradle



***

# Music Box

## Arduino

## GUI

***

# Other contributions

## Kivy and Raspberry Pi

### Window Providers

### Disabling Desktop

## Magnetic Trees

## MIDI Synth board

