For this exercise we are instructed to find three parameters from a given signal. In order to extract certain characteristics, the relationship between then mean, variance, and power spectrum of the data was analyzed. Using the equations given we can setup matlab code to evaluate certain fits and models. Particularly, the equations below allow us to extract important information from the signal.

![](https://user-images.githubusercontent.com/97854213/150035339-a9ddce5e-efe2-4abe-abb5-e60de8c63e0f.png)

Where I and the variance can be calculated using the matlab function, mean and var respectively. From there, these formulas can be used to calculate useful features, such as i, the amplitude and Np, which will be used to find lambda from this formula,

![](https://user-images.githubusercontent.com/97854213/150035352-c1ced911-4937-4ea7-abd5-3803d89105b3.png)

By using the formula:

![](https://user-images.githubusercontent.com/97854213/150035361-86d6efc1-0201-42b5-be12-cec26d70ad37.png)

We can relate the magnitude squared of the FFT of the signal to tau, and fit it respectively. Doing so and plotting the results while changing tau around yields different response, especially when using different initial values for the FFT. If we merely use the first value and attempt to fit the tau to this curve, we come up with this,

![](https://user-images.githubusercontent.com/97854213/150035363-a4eee425-fae8-4e58-b7e4-64c130653f0c.png)

Where the green trace is the left hand side of the equation and the blue is the RHS.  Using this setup, I attained 
Amplitude i  = 1.4225v
Rate λ = 3.0530hz
Tau = 0.7s

As can be seen from the plot, the initial flatline is almost nonexistent using that initial value of the FFT. In order to rectify this, I took the average of the first 10 values of the magnitude squared and used that as the initial value (numerator of RHS). Then changing tau around to fit the curve I ended up with this 

![](https://user-images.githubusercontent.com/97854213/150035370-dfc9926b-0bd1-4a21-ae7d-a03cf804f1fb.png)

Which I think is a curve much more indicative of the system. This setup yields values:
Amplitude i  = 1.4225 v
Rate λ = 30.5298 hz
Tau = 0.07s

Original signal

![](https://user-images.githubusercontent.com/97854213/150035377-acdc583d-c36a-47a2-b41f-488d5fb2f863.png)



Neural noise is due to the sum of stochastic channels’ openings, vesicles’ releases, photons’ catches, etc. Different ratios of the mean and variance of the noise yield amplitudes and rates of unitary events. The power spectrum of the noise can yield these events’ time courses.