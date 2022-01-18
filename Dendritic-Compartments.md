In making the three dendritic compartments, each with their own unique inputs of excitation and inhibition as well as node voltages, the subsystems were similar in design with small alterations for compartment locations. As the central compartment would have inputs from the two node voltages, whereas the end compartments only get one node voltage. The inputs are then fed into the subsystem that utilizes certain constants such as the inhibitory and excitatory voltages, the axial and resting conductances. For the first part, an excitatory synapse is activated in an end compartment by introducing a step of increased excitatory conductance for 10 ms. This causes the voltage to positively change in the compartment which then spreads to the other two as seen on the graph:

![](https://user-images.githubusercontent.com/97854213/150037517-239df718-78eb-44f5-8535-45a3fb9bf193.png)

Where the blue represents the excited compartment, the magenta is the central, and yellow is the opposite end. The y-axis is mV and the x-axis is ms. It’s clear that the voltages drop significantly when moving from compartment to compartment, and there is a small time shift in the peaks for each compartment as it takes time for the current to travel in between them. The peak values for the dendrites:
P(1) = 11.23 mV
P(2) = -38.55 mV
P(3) = -47.16 m
When a shunting inhibitory synapse is placed in the central compartment, it acts against the current flow from the excitatory synapse at the end. There is still a voltage spike in the first compartment, however the middle and other end do not see the major voltage change because of the shunting mechanism. There are also small time shifts comparatively.

![](https://user-images.githubusercontent.com/97854213/150037523-d832e5e8-149d-4d76-a991-3cab73061866.png)
 
The three peak voltages:
P(1) = 10.84 mV
P(2) = -49.65 mV
P(3) = -49.94 mV
Thus the percent differences were 
%P(1) = 3.5%
%P(2) = 28.8%
%P(3) = 5.9%
So the middle compartment saw the biggest percent change. The only reason the opposite end did not see a bigger change was because it did not have a large spike to begin with. 
Now when the location of the synapses are switched so that the excitatory is now where the inhibitory was and vice versa we should likewise see a change in the voltage plots from the different compartments. Because the shunting now cannot work on the adjacent compartments, as the shunting is on an end compartment now. This effectively demonstrates the on-the-path layout of the dendritic tree.
 ![](https://user-images.githubusercontent.com/97854213/150037534-f8df2127-ee77-4400-91de-7284df98c957.png)

The central compartment now has the highest peak because it’s the one being excited, while the end not being inhibited has a moderate size peak, and the inhibited compartment flatlines. Sara X wins by appropriately displaying the on-the-path model.

Overall SIMULINK model
 
![](https://user-images.githubusercontent.com/97854213/150037545-9f2a6bf8-33c6-4fcd-a638-91b0ed877e44.png)
(in the second dendrite the output should say V2)




![](https://user-images.githubusercontent.com/97854213/150037549-6e25c445-bc7c-4336-99f8-c15be9408166.png)
Compartment 1 (top compartment) subsystem, Compartment 3 is a mirror with different inputs

 ![](https://user-images.githubusercontent.com/97854213/150037565-17ff18fe-2ded-4299-971e-7c44464338f0.png)
Node 1  - Node 2 is a mirror with different inputs



![](https://user-images.githubusercontent.com/97854213/150037575-e7361028-827f-4892-9975-d468f621ef90.png)
Compartment 2 (similar to 1 and 3 except with an extra nodal voltage input) (V1 is really V2)


The cable equation describes potential propagation in neural “cables,” with  time- and space-constant parameters. One can also decompose branching structures into RC compartments and simulate the system of equations. Interactions in dendrites can be nonlinear, as in shunting inhibition.

