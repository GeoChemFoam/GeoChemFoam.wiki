In this test case, we simulate the dissolution of a rising gas bubble immersed in liquid water. We consider a 2D domain of size 1.2 cm x 2.4 cm. The left boundary is defined as a symmetryPlane, so only half of the gas bubble, initialised as a square of size 2mmx2.2mm is considered. The bubble is immersed in liquid water. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 10. As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly dissolves.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D/`. Copy the tutorial into the runs directory `cp -r $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D/ $GCFOAM_RUNS/risingBubble2D/.`.
2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/risingBubble2D`. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). You will then need to copy the case in the result in the runs directory after each step for visualisation.

2. Run the `./createMesh.sh` script to define the domain and mesh it. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/* $GCFOAM_RUNS/risingBubble2D/`.

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleMesh.png)
Fig. 1 Mesh for dissolution of rising bubble in 2D. 

3. Run the `./initCase0.sh` script to define the fluid properties and initialise the bubble. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/* $GCFOAM_RUNS/risingBubble2D/`

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleInit.png)
Fig. 2 Initialisation for dissolution of rising bubble in 2D. 

4. Run the `./runCase0.sh`. This script use interGCFoam with no gravity to set the bubble to capillary equilibrium. To check if the bubble is at equilibrium, look up the end of the interGCFoam0.out file. `tail -n 22 interGCFoam0.out` If the bubble is at capillary equilibrium, the last pc Initial Residual will be lower than 1e-4.
![risingBubble tail](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleTail0.png)

If the bubble is not at equilibrium, increase the TotalTime and re-run runCase0.sh unitl it reaches equilibrium. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/* $GCFOAM_RUNS/risingBubble2D/`

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubble0.png)
Fig. 3 Equilibrated bubble at T=0 for dissolution of rising bubble in 2D. 

5. Run the `./initCaseTransfer.sh` script. This script define the fluid and species properties and put the gravity back on for the transport simulation.

6. Run the `./runCaseTransfer.sh` script to run the transport simulation. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/* $GCFOAM_RUNS/risingBubble2D/`
 
![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubble.gif)
Figure 4: Numerical simulation of dissolution of a rising bubble in 2D.

7. Run the `./processTransfer.sh` script. This script calculates the phase saturation.
```
cat sat.csv
time sat1 sat2
0 0.984722 0.0152778
0.002 0.985229 0.0147705
0.004 0.985434 0.0145661
0.006 0.98559 0.0144104
0.008 0.985722 0.0142778
0.01 0.985841 0.0141589
0.012 0.985951 0.0140485
0.014 0.986055 0.0139446
0.016 0.986155 0.0138452
0.018 0.986252 0.0137485
0.02 0.986347 0.0136534
0.022 0.98644 0.0135598
0.024 0.986533 0.0134674
0.026 0.986624 0.0133756
0.028 0.986716 0.0132843
0.03 0.986807 0.0131932
0.032 0.986898 0.0131022
0.034 0.986989 0.0130112
0.036 0.98708 0.0129201
0.038 0.987171 0.012829
0.04 0.987262 0.0127378
0.042 0.987353 0.0126466
0.044 0.987445 0.0125554
0.046 0.987536 0.0124642
0.048 0.987627 0.0123731
0.05 0.987718 0.0122822
0.052 0.987809 0.0121915
0.054 0.987899 0.012101
0.056 0.987989 0.0120107
0.058 0.988079 0.0119208
0.06 0.988169 0.0118311
0.062 0.988259 0.0117414
0.064 0.988348 0.0116521
0.066 0.988437 0.011563
0.068 0.988526 0.011474
0.07 0.988615 0.0113853
0.072 0.988703 0.011297
0.074 0.988791 0.0112088
0.076 0.988879 0.011121
0.078 0.988966 0.0110335
0.08 0.989054 0.0109464
0.082 0.989141 0.0108595
0.084 0.989227 0.0107728
0.086 0.989314 0.0106863
0.088 0.9894 0.0106001
0.09 0.989486 0.0105141
0.092 0.989572 0.0104285
0.094 0.989657 0.010343
0.096 0.989742 0.0102579
0.098 0.989827 0.010173
0.1 0.989911 0.0100885
```