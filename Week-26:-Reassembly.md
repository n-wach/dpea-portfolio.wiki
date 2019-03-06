# Monday
On Monday, I finished CADing the new primary Electrical Panel.  Caleb laser cut the part during 1st, and I tapped it during 2nd.  Then, in 3rd, I started attaching some of our electronics.  

Here is a picture of the board at the end of Monday:
![](https://i.imgur.com/BsVg2bD.jpg)

Unfortunately, for laying out holes onto this play, I had used "ODrive with Carrier" found in Common Parts.  This assembly had a much smaller base board then we were using.  As a result, the holes in our plate were in the wrong spot.  I got write access to Common Parts and renamed the file to denote that it was a smaller than typical board.  I exported a DXF of the smaller acrylic plate, and planned on laser cutting it tomorrow.

# Tuesday
I spent all of first period, trying to get a spot on the Laser Cutter to cut my DXF.  Then, when a spot finally opened up, I realized that I never checked-in my DXF file!  So, I dashed over to the Juicedome and recreated the DXF, this time checking it in.  The laser cutter was still free when I returned to the machine shop, and I soon got my part cut.  I was able to cut it out of our old electronics plate to save on material.  This proved to by a slight problem, however, as when I went to screw in the ODrive, I discovered that the acrylic was thinner than the other "carrier" plates we used, such as the ones under the Pi or RS-485 level-shifter.  

This was problematic because the threading on the little white standoff-pegs was longer than the acrylic was thick.  This resulted in slight protrusions on the bottom of the board, which was supposed to lie flush to our base board.  I solved the problem by taking some wire cutters and cutting off about a 16th of an inch of the threading.  Messy, and probable should have re-cut the plate, but it works and the difference in height can only be seen if you're looking for it.  

In 2nd, I began wiring together our electronics.  I ziptied a USB cable into a nice loop between the ODrive and Raspberry Pi.  Simultaneously, Blake made a pair of power wires for the ODrive, and Jack made some wires to power the Pi.  Now that we have 3 fuse boxes (5v, 12v, 24v), almost every component will be powered through them and we will get rid of all the misc. power supplies plugged into our power strip.  

By the end of 3rd, I had slid the primary electrical panel into the project and attached the Arduino, two expansion boards, and 4 piston solenoid relays to the fuse boxes.  It's looking really nice.

# Wednesday


