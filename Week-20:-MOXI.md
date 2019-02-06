No school on Monday for MLK Day.

# Tuesday

On Tuesday, I did some final testing of the Newton's Cradle project and was feeling pretty good about it.  I employed some other students to try to break it while I worked on the Guitar.  There are several improvements we can make to the guitar, but all of these will involve a huge rewrite of our codebase.  Basic outline of possible future changes:

* subfrets - each fret can have multiple positions that will reduce motor movement and reduce string buzzing/stop us from banning positions
* accompaniment/melody splitting - play chords while sending melody to MIDI synth
* non-linear frame simplification/pathfinding - sometimes it would be better to simplify a previous frame than the current one

All of these will be challenging to implement and work together.


Before the end of the day, I discovered a problem with 3 of the projects we were about to send to MOXI.  The raspbian desktop was rendered under the kivy window and input events propagated to it.  This allowed someone to turn off the pi!

The fix was simple.  Change from a desktop environment to a CLI one:

```
sudo raspi-config
-> Boot Options
-> Desktop/CLI
-> Console - Autologin
```

I did this to all three projects.

# Wednesday

During school, I continued working on the Guitar code.  I think we will be doing subfrets first, simply because they are easy to add the current setup.

After school, I helped Mr. Harlow and Blake with the Bernoulli.  I (recounting my year of wire bending as a freshman) bent some steel wire into a mesh to prevent people from dropping things into the fan.  We determined that we could mount it between two metal disks below the end of the tube.  By the end of the day, Mr. Shelton made us another disk and we secured the mesh in place with some epoxy, letting it dry overnight.

# Thursday

On Thursday, I helped Blake finalize Bernoulli.  This mainly involved attaching the tube with the newly-installed wire mesh.  Unfortunately, during our installation, a slightly smaller pipe fell right into the tube and into the fan.  To get the tube out, we enlisted the help of Albert Miao, who, calling on his asian culture, was able to fashion a pair of makeshift chopsticks out of two metal rods and some tape.  Albert successfully pulled the pipe out of the fan and we could continue working.  The project was basically finished by the end of 2nd, and was sent off to MOXI by 11.  

In the afternoon, Blake and I drove down to MOXI to meet up with some other people who were working on installing our exhibits.  We made sure everything was running, and gave operating instructions to the staff.

# Friday

On Friday morning I went to MOXI along with ~6 other students for a media event.  There were some interviewers who asked us about our projects and the DPEA program.
