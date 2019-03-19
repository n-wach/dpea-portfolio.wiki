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

On Wednesday, Jack was finishing up with the secondary electrical panel.  I took the time to wire in our old key-power switch to the key panel.  I had to drill a hole in our piston-solenoid acrylic board to make the wires shorter.  I learned there is a special drill bit with only one groove that will make shattering the acrylic less likely.  

By the end of the day, I disassembled some of the 8020 to allow us to insert the secondary electrical panel.  Jack finished laser cutting the board, and we tried to fit it in.  Unfortunately, it was slightly too wide.  Tomorrow we will deal with this.

# Thursday

On Thursday, Jack and I decided to use the laser cutter to shave off about 0.5" from the side of the panel.  This was a lot easier than I expected--I found a rectangular DXF open on the laser cutter computer.  Then, I removed the holes from the inside so it was simply a rectangle.  Then, I was able to resize the rectangle into a long, narrow line.  I sent it to the printer, and lined up the part.  It cut it off cleanly.  I had to file down the corners to fit the 8020, but that didn't take too long.  

Caleb had made some parts for us to create a splash guard for when we emptied the compressor's oil.  I was able to get them installed, and it looks very good.

By the end of 2nd, the board was in the project, and the 8020 was reassembled.  However, we realized that, due to the new layout of the bars, we would have to add some anchor fasteners to put it all together.  During 6th, I learned how to put those in, and nearly finished putting the 8020 back together completely.

# Friday

Friday was another productive day.  We wired up more of the electrical components--the two power supplies, a new fuse box, etc.  I redid the wiring for the AC power plug to fit the new design, and had to route a wire over to a beam near the compressor to ground the thing.  

I also took a look at the Amp.  The way it was installed had the knobs away from the access panel.  This was undesirable--we wanted all knobs to be accessible.  However, if I flipped the amp around, the power port was covered by the 8020 beam that supported the amp.  I ended up digging through the extra 8020 pieces behind the machine shop to find one about an inch longer.  I tapped the ends, and replaced the one in the project during 6th.  I also put new Velcro and added a new 5v power line up to the amp.  Power supply included with the amp was 5.7v, so we were lucky that the amp could run off of 5v.  

