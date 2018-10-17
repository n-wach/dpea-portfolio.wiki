# Monday
Seeing as this was out last major opportunity to clean up the wiring inside the guitar project, Jack and I wanted to make it perfect.  On Monday, we basically disconnected every wire and power cord in the machine.  This included the 24 wires going to the pneumatic piston controllers.  I cut and recrimped the power and data wires going to the RS485 board so they weren't as long, and couldn't be put in backwards.  I also moved the rainbow ribbon cable under the circuit boards.  Jack began to cut/tin/crimp new wires for the pneumatics, and I found some snakeskin wrap, to use on Tuesday.

Blake also finished up with the ODrive installation.

# Tuesday
On Tuesday, I put the 4 power cables going to the 4 relays in a snakeskin wrap, and heat-shrunk the ends.  I wasn't positive that these were rewired correctly, so I made a note to check them before turning the machine on.  I repeated the snakeskin process for the 4 data wires going to these relays.  The snakeskin looks really slick.  I also took the time to clean up the other wires.  I rerouted the monitor and ODrive cables to the pillar that had the amp's power.  I decided to snakeskin the 3 wires going to the ODrive.  I added a ton of zip ties to hold the wires together.  Now, there are no longer random wires hanging through the machine.  Everything is secured and follows along one central bus.

Jack finished making the 20 wires for the pneumatics, so we began the gruelling process of unscrewing the old wires and screwing in the new.  After we finished the 4 going to the Arduino MIB, I put them in a snakeskin.  We were unsure how to route the remaining 16 wires, leaving the issue for Thursday (Wednesday was Senior Activities Day).

# Thursday
On Thursday morning, Jack and I finished installing the remaining wires.  Below is a diagram of the wiring, showing how we routed each bus.

![Wiring](https://i.imgur.com/FqGw5ew.png)

After celebrating, I started to work with my [Microsoft Surface Tablet](https://www.adorama.com/miklh00001.html).  I connected power to the Guitar's Raspberry Pi and monitor, and followed Mr. Harlow's instructions to configure the network.  I was really excited to finally be using a proper IDE.  Later at work (FLIR), I actually decided to use a similar setup to execute in a linux environment from my windows machine.

# Friday
On Friday we turned on the entire Guitar project.  To our surprise, nothing immediately burst into flames!  Thinking the hardware was installed, I began modifying our code.  First, I tested and reprogrammed the Arduino so the mute pistons were added to the `PISTON_PIN_MAP`. 
Then, I started to work with the ODrive.  Blake had developed a module for controlling the ODrive motors so I started by adding that to the project.  However, as I began to use it, I was unable to get the motor to move.  The ODrive confirmed the motor's existence, but any calls other that `calibrate` did nothing.  I talked with Blake, who would take a look during 6th period. 

When I came in during 6th, Blake said that the ODrive was not longer even detecting the motors.  Eventually, we discovered this was due to the USB Port on the Raspberry Pi.  Switching the port allowed the ODrive to detect the motor, but it still wouldn't move!  

For the last 10 minutes of 6th period, I broke apart some circuit boards--pretty fun stuff.