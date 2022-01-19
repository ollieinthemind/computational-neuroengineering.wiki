In order to determine the firing percentage of a neuron for a particular gaze and visual angle, we employ the guassian equation to approximate the system.  By arbitrarily giving an optimum visual and gaze angle for the neuron, we can see how the neuron reacts depending on the actual visual and gaze angle.

![](https://user-images.githubusercontent.com/97854213/150039121-fdaffba0-e7c8-4294-9e3a-db0729516816.png)
 
Here it can be seen that the optimal angles were g = 0 and s = 0 because the peak firing rate occurs at these angles. For different optimal angles we’ll see a shift in the peak of the graph
 

![](https://user-images.githubusercontent.com/97854213/150039151-bb50be98-3979-4bd2-b45a-b0bd65184f58.png)
Here, the optimal angles are no longer 0 and 0





For the second part, we employ a population of neurons that each code specifically for a certain optimal visual and gaze angle. However these neurons are then subject to a given weighting that affects output. The desired output for normal is to have peaks occur on the anti-diagonal of the population of neurons. Or in our case when i + j = 32. This means that the population is weighted to fire only when s+g is a specific value, otherwise the firing rate should be minimized elsewhere. This effectively means that this population is tuned to a specific location of (s+g) angle. By utilizing the dot product of the responses of the neurons to different angles, and the weight matrix, we can come up with a plot of how the firing rate changes as the angles of s and g change.
![](https://user-images.githubusercontent.com/97854213/150039169-69ea91b4-5acc-4521-af4f-c8cddc7b9018.png)
 
Here we can see the peak occurring along the line g=-s which can also be thought of as the antidiagonal. From this we see that firing always occurs at the same (s+g) in this case it’s zero. This is how a normal system works.
 



