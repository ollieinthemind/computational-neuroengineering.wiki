In order to test stability in the weighting, a simulink model was build with a subsystem describing the synaptic normalization equation:

![](https://user-images.githubusercontent.com/97854213/150036235-ed67f241-7586-4a01-b804-7ba6a33e9a22.png)

where v is the dot product of u and w

We observe the weights of the inputs over time of 10 second, 100 seconds, and 1000 seconds. Over 10 seconds the weights vary as follows,

![](https://user-images.githubusercontent.com/97854213/150036251-f370e3bb-38cf-441c-92df-d9f5e3e52393.png)

With the yellow representing the first input’s weight, the magenta representing the second, and the cyan representing the third. With these seeds, it seems the second input had the largest weight over this time period.
u*_1 = 0.3244
u*_2 = 0.3613
u*_3 = 0.3143
which has a sum of 1 so it is verified that the normalization did work.

For 100 seconds, the output of the weights looks as follows:

![](https://user-images.githubusercontent.com/97854213/150036257-6ba5713b-17b7-406c-9edc-ecc780e64e9a.png)

Here it can be seen that indeed the first input’s weight does take off away from the other two due to its difference of mean value.
u*_1 = 0.6721
u*_2 = 0.1431
u*_3 = 0.1848
It seems it took about 90 seconds to reach 2/3 and the winning weight shows that because the input generally fires more (due to the higher mean) it’s going to be weighted more based on the model. 
For 1000 seconds the system takes a drastic turn, and the model becomes unstable:

![](https://user-images.githubusercontent.com/97854213/150036270-91593823-d6d7-4f57-8ea1-ba51611cca81.png)

This is mainly due to the fact of the weighting system and that the first and second input shoot off to infinity. There is a limitation to the system in that there aren’t limits to the weights. The rule that is implemented in this model is that all weights must add up to 1 however this is not the only thing needed for the system to be stable, there has to be a ceiling and a floor for the weights so that they don’t shoot to infinity (or negative infinity). To stabilize the system we might add the fact that weights can not exceed 1 or go below 0 so that over a long period of time, the weights stay stable. The values obtained from this unstable system at 1000 seconds:
u*_1 = 3.034*10^9
u*_2 = -4.886*10^9
u*_3 = 1.852*10^9


Overall SIMULINK model

![](https://user-images.githubusercontent.com/97854213/150036283-88349584-9420-4d7c-9ba8-60b54999daa7.png)


Synaptic normalization subsystem:

![](https://user-images.githubusercontent.com/97854213/150036288-8cebbd64-2776-42ac-b93b-73fd71b66249.png)


Hebbian models are feedforward networks with instantaneous responses compared to synaptic changes. Input-output correlations drive changes
of synaptic weights. BCM (Bienenstock, Cooper, and Munro) or covariance rules allow LTD, and sliding thresholds or synaptic normalization allow stability.