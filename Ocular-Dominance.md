
For normal sigma values, the data for ocular dominance varies over time. At time = 0 we have a plot that looks like random noise, with ocular dominance being governed by randn.
 

Then at time = 100, there is more regularity governed by the cosinusoidal-ish shape of the K matrix. 
 

Where the overall time of ocular dominance is shown below,
 
We can see how the dominance shifts as time progresses, where the dark bands represent right ocular dominance and light bands represent light bands. 

When we change sigma 2 to be 32 instead of 16 we’ll see the frequency of the banding decrease. So that the final time will have less alterations between left and right dominance. 
 
We can see the lack of bands at the final time at the bottom of the plot. There are about twice as many in the initial (normal) plot than in this altered plot. 

When Sarah X changes sigma 1 to 4 we can see the effect of the compensation. 
 
While this is closer to normal than before, the frequency could still be a little larger in order to better compare. I would say she undercompensated, because when sigma 1 is changed to 1, the final plot is more closer to normal:
 
Here there are 7 dark bands and 6 lights bands, the same as in the normal plot. Sigma 1 should probably be closer to 1 or 2, rather than 4. 




