# Monday
On Monday I figured out the differences between the internal pathfinding logic of `Guitar.PLAY_MODE_STRUM` and `Guitar.PLAY_MODE_HAMMER`.  Basically I let the guitar play the rear notes from any position as long as the string isn’t already used by a piston.  

# Tuesday
On Tuesday I learned about networkx, and added start and end nodes to the `FretNode` `Graph`.  My research into networkx also allowed me to clean up some of the Node code.

# Wednesday

On Wednesday, I finally started up the guitar, and ran the program.  As always, there were several minor bugs and problems, but after 10 minutes of troubleshooting, the program executed successfully.  The first song I played was Jinglebells!  Here’s a video: https://drive.google.com/open?id=16HDzGbWyWja0mkWyAnZOApWdhRgTk-aP

I tried playing other songs with varying success for the remainder of the day.  `Guitar.PLAY_MODE_STRUM` doesn’t work very well, and likely won’t work well until we have a visual aid for when to strum.