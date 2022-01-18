![](https://user-images.githubusercontent.com/97854213/150033462-4c4f192a-bd62-4b9c-85d7-94961321915f.png)


![](https://user-images.githubusercontent.com/97854213/150033366-fdce1fed-460e-47fd-9d47-979224905091.png)


Implementing the active and inactive rhodopsin equations in simulink, using a single light pulse (pulse generator) with a duration of 0.1, we are able to get a response. By altering the light pulse amplitude, we can then see different responses in the active rhodopsin spike. To test if this response was linear, I simply altered the light amplitude, in increments of 1, from 1 to 5. Doing so yielded this plot.


![](https://user-images.githubusercontent.com/97854213/150033104-ca7f9634-4a63-4986-af3e-d1fce48edd15.png)


Where active rhodopsin is on the y axis and light intensity is on the x axis. Thus it clearly shows that this response is linear.
 
When the calcium is buffered to zero, this results in the first term on the RHS of the active rhodopsin equation being zero. And since our initial conditions for the differential equations are set to zero, there is no change throughout the system, in either the active or inactive rhodopsin. Active rhodopsin values remain 0 for the entire time. Thus there is a flatline for any rhodopsin graph, including the light intensity.

![](https://user-images.githubusercontent.com/97854213/150033113-f0998ca6-1674-45e7-8b6e-5dd66b717d58.png)

Finally, for PDE with normal conditions, the same type of experiment was employed as in the first part, changing the light intensity from 1 to 5 in increments of 1. After getting the max values of PDE concentration, this yields the plot below,


![](https://user-images.githubusercontent.com/97854213/150033134-189702d7-c1b2-45fe-bf6f-55ddde6c1d63.png)

The plot is also linear wrt light intensity.

Simulink model

![](https://user-images.githubusercontent.com/97854213/150033143-0cc66862-5f96-499b-b451-a5f05067cbdc.png)

active rhodopsin subsystem:

![](https://user-images.githubusercontent.com/97854213/150033153-145ba31b-67dc-4713-9e8e-7d6639bae2f2.png)

Inactive rhodopsin channel:

![](https://user-images.githubusercontent.com/97854213/150033165-51c67255-6f95-41c2-b42f-e7e5a4dab077.png)


PDE Subsystem:

![](https://user-images.githubusercontent.com/97854213/150033186-1ff2df49-c6d3-4e20-a772-015813f34bbe.png)