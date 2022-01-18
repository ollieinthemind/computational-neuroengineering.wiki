In order to attain certain probabilities for the vesicle release, we employ the P(m) equation:

![](https://user-images.githubusercontent.com/97854213/149680448-831c799c-68a3-443a-9d34-457750048ae5.png)

And using the parameters given, lambda = 0.4 for normal conditions. This gives us the probability of m vesicles being released. Using this in MATLAB we can get probabilities for 0, 1, 2,  and 3 vesicles released (after 3 the probability is negligible). Using these numbers, and the idea of partitioning a line into these different probability lengths. Then picking a number using rand and figuring out where it falls on the line represents the amount of vesicles released. If it falls between 0 and P(0) then it represents 0 vesicle release and thus 0 voltage. If it falls between .P(0) and P(0) + P(1) then it represents 1 vesicle release. Etc for the other probabilities. From there, we use randn with mean of 1.2 mV and standard deviation 0.1 and pick a value from there to represent the voltage generated from the single vesicle release. This same process is repeated for 2 and 3 vesicles except the randn is used 2 or 3 times depending on how many vesicles are released. For lambda = 0.4, this method generates this end-plate potential plot:

![](https://user-images.githubusercontent.com/97854213/149680459-a34cc495-fcc4-4982-99a3-39ba52167177.png)

As seen from the graph there are a large amount of failures, which is expected given the probability of releasing zero vesicles is about 67%.

See matlab code in <<>> code