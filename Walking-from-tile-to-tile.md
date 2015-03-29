# Simple motion
For a tile-based movement, when a player moves from one tile to the adjacent one, there are two ways to update/set his position: a) create an animation in some game engine and attach it to the player model; b) re-calculate and set the coordinate of a player manually. 

Here is a simple way to calculation the position of a player:

d(t) = D *  [ sin ( pi t / (2T) ) ]^2

This gives the displacement d from a previous position as a function of time. Say, you pressed a button "walk forward", then the timer starts with t = 0 and your initial displacement is

d(0) = D *  [ sin ( pi 0 / (2T) ) ]^2 = 0.

Then it starts increasing and by the time t = T the player will be displaced by 

d(T) = D *  [ sin ( pi T / (2T) ) ]^2 = D.

Thus the player covers the distance D in time T. In addition to this, you may want to add slight vertical "bobbing":

h(t) = H*sin ( pi t / T ), H is the maximal vertical shift while walking. It should be really small, say 5-10 centimeters (2-4 inches).

Finally, if you need to know how the speed of the player changes in time, here are the expressions:

v(t) = pi*D/(2*T)*sin(pi*t/T) for the horizontal displacement and 

w(t) = pi*H/T*cos( pi t / T ) for the vertical.