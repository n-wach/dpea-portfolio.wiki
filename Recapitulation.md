This is an overview of everything I've done as a senior in the Dos Pueblos Engineering Academy.  For specifics, please read the individual entries for each week--many will be linked here as their content is mentioned.

***

# Library for communicating between Raspberry Pi and Arduino

At the start of the year, I worked to develop a fast, intuitive, and versatile mechanism to communicate between a Raspberry Pi and an Arduino.  Communicating between these two boards is a really common problem in our projects, and there was a variety of different solutions out there.  Unfortunately, all of them were implemented differently, were difficult to use, and tailored for use with a specific project.  

## RS-485

RS-485 is widely used in industry for long-distance, high frequency communication.  RS-485 is consists of 4 wires: RX+, RX-, TX+, TX-.  The specification describes how to twist these wires together, and the voltages to use.  It is used for serial communication and does not describe any sort of communication protocol.  Any number of devices can be attached to a single RS-485 line.

The academy already used RS-485 to communicate between Arduinos using their Arduino Multi-Interface Boards (AMIBs) in the Carousel of Physics, and a board for a Raspberry Pi (RPi MIB) had been created to connect one of the Raspberry Pi's UART ports to a RS-485 port.  I was tasked with creating a system that would communicate across RS-485 and connect Arduinos to a Raspberry Pi.  The resulting system treats the Raspberry Pi and the Master, and the Arduinos as its Slaves.  Slaves cannot talk unless they've been talked to, in which case they respond with data, with no data, or with a command repeat request.

## SerialSlave

For the low level Arduino implementation, I mostly reused the code from the Carousel of Physics.  This code listened on the RS-485 Port for incoming packets.  Each Arduino had its own Address, and ignored messages unless they were sent to its Address.  

Packet structure:


Master to Slave Command:

|1 byte|1 byte|1 byte       | 1 byte | 1 byte     |data length bytes|1 byte  |
|------|------|-------------|--------|------------|-----------------|--------|
|0xAA  |0x55  |slave address|command |data length |data             |checksum|

Slave to Master with Data:

|1 byte|1 byte|1 byte     |data length bytes|1 byte  |
|------|------|-----------|-----------------|--------|
| 0xAC | 0xAC |data length|data             |checksum|

Slave to Master No Data:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |

Slave to Master Resend Request:

|1 byte|1 byte|
|------|------|
|0xA9  |0xA9  |

## SerialMaster

## Library

### How it works

### Examples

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

