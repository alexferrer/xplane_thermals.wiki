## What is a thermal
A thermal is a very large "bubble" of warm air (Warmer/lighter than its surroundings) that moves upward as it is "lighter" that the surrounding (colder/denser) air. When an aircraft penetrates this air bubble, the plane is carried along with the up moving air, so it in effect is "absorbing" this lift energy and gaining altitude for free.  

Since X-plane does not have a way to change the wind speed vertically, what I am doing to simulate the energy that a thermal adds to a flying glider is to inject it using a dataref that allows me to add forward,upward and roll (faxil_plug_acf) energy into the plane. 

The problem with this, is that if I where injecting enough upward energy to "lift" the plane, it could technically hover in the air with out moving. To counter act this problem, what I do is add both lift and thrust to the energy system, so when I encounter a thermal I feel a bit of forward speed (which is the case on real gliders) and the upward energy that simulates the lift. 

bug 1
Since the plugin 'reads" the thermal and injects this to the plane every time it cycles the FlightLoopCallback  the total energy injected is a function of how fast the plugin is running.. so somehow a user need to be able to "tune" the amount of energy to make flight feel realistic. For now, I have a glider config window where you can play with this 3 factors (lift,thrust,roll) (I am looking onto how to tie this to a simulation real time function) until you feel comfortable with the simulation.

## How are thermals defined
The way I define thermals is to set a lat/lon point indicating the center of a thermal, a diameter for the size of the thermal and and a "power" number indicating how much energy to inject to the glider. 
When a plane flies inside the diameter, the plugin injects the power time 1/distance from the center, this way the closer you are to the center, the stronger lift you "feel"

I also define a Thermal Top altitude, it basically is the altitude at wghich the temperature of the thermal balances with the temperature of the air surrounding it. At this point there is no more lift (i.e, There is no more temperature differential, so no buoyancy) 

The plugin has a configure thermal menu, where you can select power, diameter, The lat/lon coordinates are generated randomly and the actual thermals generated are not those exact values but a random number using those parameters as "maximum" values 
The configure menu also have sliders to select thermal top altitude and the quantity of thermals to generate.

