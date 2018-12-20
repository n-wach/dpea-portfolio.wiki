# Junior Presentations

This week, most of 2nd period was consumed by Junior presentations.  For details on what I presented, please see [Week 15](https://github.com/n-wach/Portfolio/wiki/Week-15:-Junior-Presentations).

# Monday

On Monday I fixed some minor bugs with the integration between GUI and Conductor.  I am keeping things still pretty hacky because we plan on doing a proper recode/unification soon.

I also modified the pathfinding code.  In cases where it cannot pathfind from `start_node` to `end_node`, it removed the last node, reconnects all of the last `FretNodes` to the `end_node` and tries pathing again.  Running this on Twinkle Twinkle produced some very interesting results.  We could reach node 20 out of 32, but not 21.  However if we started at node 10, we could reach 32. 

# Tuesday

The best way to figure out the strange 


# Wednesday

During 3rd... breakthrough.  Can officially play any song now!

# Thursday

Realized we were using stale timing data, and worse, timing data was gathered incorrectly in first place!

# Friday


