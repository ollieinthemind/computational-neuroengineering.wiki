creating a simulink model in MATLAB that uses the Hodgkin Huxley model, subsystems for each channel are created individually. For the sodium and potassium channels, there are probability factors, n, m, and h that have governing differential equations implemented by the subsystems. The inputs to those subsystems are alpha and beta, which also have their own subsystems that use voltage as the input. From the channel probabilities, and the given parameters, the loop can be completed and the entire HH model can run appropriately. 

![](https://user-images.githubusercontent.com/97854213/149679669-275e73ca-b0d5-4823-96ce-34fdce622ec4.png)

![](https://user-images.githubusercontent.com/97854213/149679810-108c027c-6f52-44be-aab8-d8f1a1cc30e3.png)

Current Equations

![](https://user-images.githubusercontent.com/97854213/149679812-4fd6e7ed-6888-4259-9860-715843ecc135.png)

n, m, and h subsystem differential equations

![](https://user-images.githubusercontent.com/97854213/149679816-654c5f0d-11fd-4990-aee6-c2fc9728b4fd.png)

alpha and beta input equations

![](https://user-images.githubusercontent.com/97854213/149679820-ce806b0f-17da-4faf-9c98-94fdb4c5b7d0.png)

voltage output for 100ms, 7 action potentials are generated from the current step implemented in the system. In order to get initial values for the differential equations (V, n, m, and h) the input was cut off and the system was allowed to run to resting. At resting the values were obtained and then implemented. 


