# Monday

On Monday, I continued reassembling the guitar.  I tapped the two mounting blocks for the bearing holder and the motor.  Then, I drilled and tapped two holes for some 4-40 button head screws to hold a bearing into to the bearing holder plate.  

I attached the two parts to the base plate, which allowed me to put in the lead screw and nut.  Unfortunately, this caused me to realize two problems.  

First, the height of the lead screw nut was much less than expected, which meant that it was not flush with the linear bearings.  I was not sure why this was the case--they were flush in solidworks.  It was likely just an incorrect part in Solidworks.  Anyways, I fixed the problem by simply removing one of the 3 spacer plates on each slider.

The second problem was that the lead screw was too long.  After I had attached the encoder, it was about 0.15" too long, and the bearing plate could not go on.  During 6th, I went to the machine shop and lathed down the lead screw by about 0.25".  

Our parts for the chassis were going to be made by Mr. Shelton that afternoon, to be ready by Tuesday.

# Tuesday

The first thing I did on Tuesday was to grab our newly-routed parts from the machine shop and bring them to the Juicedome to debur them.  After taking off the extra-large burs, I tossed them into the tumbler.  The tumbler can be turned on by pressing the green button.  I threw all of the parts in together, which turned out to be a mistake as they stuck together causing some faces to not be evenly tumbled.  

While those were tumbling, I began to zip-tie the wires in the project.  I secured the power wires together, as well as the 5v lines going towards the amp and synth.  Unfortunately, I discovered that the new ODrive has slightly larger wires than the last one, which meant that our old cable wouldn't work.  With the help of Jack, we soldered on new female connectors to fit the new motor.  

The Guitar wasn't perfectly lined up with the linear slider.  The end has a piece coming up in a U shape for the top of the Guitar to rest in.  However, the guitar was about a quarter inch off center.  This would be problematic with our pistons.  To fix it, we made the holes under the Guitar larger.  Then using washer, we were able to get the Guitar a bit closer.  We may have to make further changes once the pistons are installed.

During 3rd, I worked with Mr. Harlow to prepare to bend the parts for the chassis.  I marked the parts with sharpie, then scratched them with a caliper locked to the correct distance.  Then we headed to the machine shop to get the bender set up.

Three aspects affect a bend:
* Maximum depth of punch changes the angle of the bend
* Insertion distance affects where the bend occurs
* Insertion angle should be perpendicular to the punch or else the bend won't be parallel to the edge of the part

For each of the 3 parts, we have 5 complete parts and 2 blanks.  These will help us calibrate the machine (we only need 2, 2, 1 of each bent part--plenty extra).

I've learned how to adjust the plate bender, and will try to get everything bent tomorrow after we return from the Montecito Bank and Trust data center.

# Wednesday

In the morning, we took a trip to Montecito Bank and Trust to look at their Data Center.  

We got back at the start of 3rd.  I spent the next hour bending the aluminum parts that were routed the other day.  It is very difficult to get all the different things lined up.  I had particular difficulty getting the 90* angle down, as the angles of parts varied greatly.  Even just having holes near the bend changed the angle.  

Nevertheless, I got a few parts bent well enough.  I might want to try to bend them a little more by hand, but they'll work.  After choosing the best parts, I added nut-inserts.  This requires using a pneumatic tool and a similar two-part casing as a rivet.  The insert screws onto the threaded end of the tool, then the tool screws the insert into the other part.  This causes the insert to become thicker and become lodged in the hole.  I had one mishap making the part, when I didn't have the insert fully lodged into the aluminum when I pressed the trigger.  This caused it to not tighten all the way, and not be flush with the face of the part.  I had to track down a drill to remove the insert.  Luckily, I finished assembling the three parts before the end of 3rd.  When I screwed the part into the slider, it looked like some of the metric holes into the linear bearings weren't going to line up.  We'll see if this is going to be a problem tomorrow--the sliders can be loosened and adjusted.

# Thursday

At the start of 2nd, I realized that the 12 holes drilled into the bottom of the chassis were clearance holes for M4 screws, which matched the Solidworks model for the linear bearings.  However, it turns out that the holes in the linear bearings were M5.  I went to a drill press and made the holes bigger.  Next, I tried screwing everything together.  Unfortunately, the two axles weren't lining up--It slid alright when all the screws were loose, but it locked up as things were tightened.  Mr. Gibson helped me figure out the problem.  The problem was that the lead screw nut block was too large.  It pushed against one side, and also lifted up both sides.  I was able to mill down the problematic sides during seminar.

During 6th, I reconstructed the slider with the modified parts, and it slid much better than before.  I also laser cut our new piston holder out of cardboard for sizing, before giving a drawing and the polycarbonate to Mr. Shelton.  I don't think it will be cut by tomorrow, which means no guitar until after Spring Break...

I also began to organize our tubing, and found enough washers to account for the height disparity of the piston plate in real life and the solidworks model--0.4" of washers.  I will probably machine spacers tomorrow because I won't have anything else to do until the piston plate is made.

# Friday

Our piston plate was still in the router queue behind all of the Ball-Wall parts that had to be made by the end of school on Friday.  For this reason, we were unable to make any progress on the hardware side of things.  We did however begin testing the electrical and audio components.  To test these, I wanted to run the Conductor on the Pi, emulating the Arduino for the Guitar, while forwarding MIDI to the Synth via the Arduino.  When I first turned on the machine, and ran Conductor.py, the motor slammed itself into the stops before cutting off power and required a reboot of the ODrive board.  Consulting with Blake and Mr. Harlow did not help, and we are unsure why the motor kills itself if the Current Limit is above 25.  The temporary fix was to lower the current limit.  Even at 10, it was still moving faster than the old motor.  

Next, I tried forwarding the MIDI messages.  I gave the Guitar's Arduino a new function: `send` that takes a `mido.messages.Message`, just as the standard `mido.io.BasicOutput.send` does.  This `send` function takes the message, calls `bytes()`, then passes it to the Arduino's `forward_midi` Callable.  However, it didn't seem to work.  I began troubleshooting with print statements, and everything seemed to be working.  The MIDI Synth was on, the Arduino had established connection and `forward_midi` was returning successfully.  I checked the Arduino code, and the MIDI synth was plugged into port 23 as defined in the code... 

Then, I looked at the actual MIDI cable, and realized that the ground and data lines were switched!  After fixing this and removing my debug prints, we the Synth was working!  

I then began playing our songs as if we had 4 rows of pistons.  We are sort of disappointed by the lack of motor movements, but also impressed by its ability to play songs without pausing.  I am tempted to incentivise it to move as long as it won't delay the song.  During this, I was paying attention to the motor and adjusting its PID variables (pos gain, etc.) to make it move quickly without overshooting.  I realized that the motor mount was coming loose from the back plate.  I took it apart, and Jack used some loctite to make sure it would stay in.  

Over spring break, I might work on the guitar code to make it more focused on the hammer-mode-only philosophy.  I will also work to more elegantly incorporate the MIDI synth into the Conductor code.






