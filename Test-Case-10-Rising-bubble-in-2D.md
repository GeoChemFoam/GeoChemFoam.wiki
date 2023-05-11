** Not updated for latest version GeoChemFoam-5.0 **

In this test case, we simulate the dissolution of a rising gas bubble immersed in liquid water. We consider a 2D domain of size 1.2 cm x 2.4 cm. The left boundary is defined as a symmetryPlane, so only half of the gas bubble, initialised as a square of size 2mmx2.2mm is considered. The bubble is immersed in liquid water. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 10. As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly dissolves.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D/`

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory cd $GCFOAM_RUNS/risingBubble2D. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D . You will then need to copy the case in the result in the runs directory after each step for visualisation.

2. Run the `./createMesh.sh` script to define the domain and mesh it. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/ $GCFOAM_RUNS/`

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleMesh.png)
Fig. 1 Mesh for dissolution of rising bubble in 2D 

3. Run the `./initCase0.sh` script to define the fluid properties and initialise the bubble. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/ $GCFOAM_RUNS/`

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleInit.png)
Fig. 2 Initialisation for dissolution of rising bubble in 2D 

4. Run the `./runCase0.sh`. This script use interGCFoam with no gravity to set the bubble to capillary equilibrium. To check if the bubble is at equilibrium, look up the end of the interGCFoam0.out file. If the bubble is at capillary equilibrium, the last capillary pressure residual will be lower than 1e-4
![risingBubble tail](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubbleTail0.png)

If the bubble is not at equilibrium, increase the TotalTime and re-run runCase0.sh unitl it reaches equilibrium. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../risingBubble2D/ $GCFOAM_RUNS/`

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubble0.png)
Fig. 3 Equilibrated bubble at T=0 for dissolution of rising bubble in 2D 

5. Run the `./initCaseTransfer.sh` script. This script define the fluid and species properties and put the gravity back on for the transport simulation.

6. Run the `./runCaseTransfer.sh` script 
![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/risingBubble.gif)
Figure 4: Numerical simulation of dissolution of a rising bubble in 2D

7. Run the `./processTransfer.sh` script