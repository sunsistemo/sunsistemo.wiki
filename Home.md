Welcome to the sunsistemo wiki!

---------
12-10-2015
---------
- Looked at adding a [softening length](http://www.scholarpedia.org/article/N-body_simulations_%28gravitational%29#Introduction) to help against the acceleration blowing up when planets get very close. This didn't help in our case because the smallest distances between the bodies (in config with many random bodies) was on the order of 0.1, while the added epsilon should be much smaller, around 1E-13. No softening length was added because it also alters the dynamics.

---------
7-10-2015
---------
- Leapfrog algorithm added. The only difference with the symplectic Euler algorithm is the first step. The first step of leapfrog takes half a time step and calculates the velocity at this time. The algorithm then continues the same as symplectic Euler, each time taking the i+1/2 time step for velocity calculation. This enhances the lifetime of the system. 

- Lighting added. Point light from heavy sunlike body at the origin + ambient lighting to see all spheres. 

- n random bodies added, n can be chosen (works best on browser between 1 and 300), position and velocity vectors are generated randomly

- found solar system initial values at http://www.aanda.org/articles/aa/full/2002/08/aa1405/aa1405.right.html

---------
29-9-2015
---------

- Decided on project name: Sunsistemo

- First Euler integration based 3-body problem

- Symplectic Euler integration 3-body problem