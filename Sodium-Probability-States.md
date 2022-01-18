Using the same concept as in the potassium probability states one can come up with sodium probability states based on this model:

![](https://user-images.githubusercontent.com/97854213/150031267-18149787-d95c-455f-8034-4f5f56f7807d.png)

and probability equations for each state:

![](https://user-images.githubusercontent.com/97854213/150031310-0e56de0e-f038-4002-a1e2-a39dbeb426ff.png)

These 5 equations are then represented in the simulink model as different subsystems, with the inputs being alpha m, beta m, and alpha h, as well as the various probabilities used in each equation. From this setup and the initial condition of 100% for the probability of being in state 1, we are able to see the time course of the probabilities of different states, the open state being the point of interest. With the initial k values, the fraction of open channels for 10 ms is depicted in this graph:

![](https://user-images.githubusercontent.com/97854213/150031327-edb21b1d-9a55-466b-b05c-92b893b5b655.png)

Entire Simulink model

![](https://user-images.githubusercontent.com/97854213/150031444-221cfcaf-b352-4d1f-b8b3-7cd109891ee3.png)

P1:

![](https://user-images.githubusercontent.com/97854213/150031459-f7391078-0b33-43c8-b81e-5bd1f7c80580.png)

P2:

![](https://user-images.githubusercontent.com/97854213/150031471-bd020534-6b3a-45aa-b0f6-db3b17c2e481.png)

P3:

![](https://user-images.githubusercontent.com/97854213/150031487-fad9446d-47e5-4a4a-bbd5-0f40d7d95251.png)

P4:

![](https://user-images.githubusercontent.com/97854213/150031487-fad9446d-47e5-4a4a-bbd5-0f40d7d95251.png)

P5:

![](https://user-images.githubusercontent.com/97854213/150031529-d9ebb53f-1c58-4eea-9705-e215e18e82e8.png)