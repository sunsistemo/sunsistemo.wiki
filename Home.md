Welcome to the sunsistemo wiki!

---------
14-10-2015
---------
* Added starfield background from [here](https://github.com/jeromeetienne/threex.planets/blob/master/images/galaxy_starfield.png).
* Made the sun bright with a glow.

---------
13-10-2015
---------
* Added initial conditions of the solar system. The values are at 00:00:00 on January 1st 1970. The data is from [NASA](http://ssd.jpl.nasa.gov/horizons.cgi) with the settings: 
```
Ephemeris Type [change] :  	VECTORS
Target Body [change] :  	Pluto (134340) [999]
Coordinate Origin [change] :  	Sun (body center) [500@10]
Time Span [change] :  	Start=1970-01-01, Stop=1970-01-02, Step=1 h
Table Settings [change] :  	output units=KM-S; quantities code=2
Display/Output [change] :  	default (formatted HTML)
```
This outputs the x, y, z and v_x, v_y, v_z values of objects in the solar system in cartesian coordinates with the sun as origin.
The masses and radii of the celestial bodies are from their wikipedia pages.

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
- Got the <https://sunsistemo.js.org> subdomain.

---------
29-9-2015
---------
- First Euler integration based 3-body problem
- Symplectic Euler integration 3-body problem

---------
29-9-2015
---------
- Decided on project name: **Sunsistemo**.

---------
2-9-2015 to 28-9-2015
---------
- Brainstorm on which project to do.
- Think of a good name for the project.
- Search for relevant literature.
- Learn how to use [Three.js](http://threejs.org/).
- Try out [babel.js](https://babeljs.io/)