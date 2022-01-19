
For normal sigma values, the data for ocular dominance varies over time. At time = 0 we have a plot that looks like random noise, with ocular dominance being governed by randn.
 ![](https://user-images.githubusercontent.com/97854213/150042851-605be10a-1218-4755-8c85-34c7a3f0d3ff.png)

Then at time = 100, there is more regularity governed by the cosinusoidal-ish shape of the K matrix. 
 ![](https://user-images.githubusercontent.com/97854213/150042859-1444fe2b-e707-4a6d-8933-cb6d8c90f474.png)

Where the overall time of ocular dominance is shown below,
 ![](https://user-images.githubusercontent.com/97854213/150042879-e4478263-b42a-48c1-ab36-ec9c688630d0.png)
We can see how the dominance shifts as time progresses, where the dark bands represent right ocular dominance and light bands represent light bands. 

When we change sigma 2 to be 32 instead of 16 we’ll see the frequency of the banding decrease. So that the final time will have less alterations between left and right dominance. 
![](https://user-images.githubusercontent.com/97854213/150042889-bb2c16aa-5edb-40e0-8722-38a68fb1aea3.png)
We can see the lack of bands at the final time at the bottom of the plot. There are about twice as many in the initial (normal) plot than in this altered plot. 

When Sarah X changes sigma 1 to 4 we can see the effect of the compensation. 
![](https://user-images.githubusercontent.com/97854213/150042898-5794bac8-7a4e-49f2-b14d-ad2f641c9c59.png)
While this is closer to normal than before, the frequency could still be a little larger in order to better compare. I would say she undercompensated, because when sigma 1 is changed to 1, the final plot is more closer to normal:
![](https://user-images.githubusercontent.com/97854213/150042909-0a861126-2c58-4f11-9856-1bfe6a6cbbf7.png)
Here there are 7 dark bands and 6 lights bands, the same as in the normal plot. Sigma 1 should probably be closer to 1 or 2, rather than 4. 




