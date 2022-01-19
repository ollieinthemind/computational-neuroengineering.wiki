In order to test if nuclei are stable we build the two different recurrent matrices and test them using the output equations to see how they differ graphically. Even though the recurrent matrices were only off a slight bit, it produces drastic changes in the output. This is the output of normal nuclei. We can see that the plot levels off and is stable as our time goes to infinity. 

![](https://user-images.githubusercontent.com/97854213/150040485-575be377-169a-42c8-adb0-07cd110ac546.png)
 
For the unstable nuclei however, the output goes to infinity as time goes to infinity. To see why this happen we can look at the eigenvalues. The small difference in adding 0.5 to the values on the diagonal of the recurrent matrix produces eigenvalues that are slightly different. The most notable is the last eigenvalue because it’s greater than 1. Plugging this into the equation for c yields exponential terms where the negative sign cancels with the other, leading to exponential terms that shoot to infinity, thus instability.

![](https://user-images.githubusercontent.com/97854213/150040540-cfa1e67b-55ae-4c14-8a58-6917ce0c5a47.png)