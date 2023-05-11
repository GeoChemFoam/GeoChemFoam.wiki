** Not updated for latest version GeoChemFoam-5.0 **

In this test case, we simulate the dissolution of a rising gas bubble immersed in liquid water. We consider a 2D domain of size 1.2 cm x 2.4 cm. The left boundary is defined as a symmetryPlane, so only half of the gas bubble, initialised as a square of size 2mmx2.2mm is considered. The bubble is immersed in liquid water. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 10. As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly dissolves.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D/`

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory cd $GCFOAM_RUNS/risingBubble2D. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D . You will then need to copy the case in the result in the runs directory after each step for visualisation.

2. Run the `./createMesh.sh` script to define the domain and mesh it

2. Run the case with `./runCase.sh`. Then copy the results into your runs directory `cp -r ../risingBubble/ $GCFOAM_RUNS/`

3. Paraview can be used to visualise the evolution of the concentration field. The colours represent the concentration of gas component and the white line the gas/liquid interface. As it dissolves, the bubble slows down and become more circular. The simulation was stopped at t=0.04 s, but can be run for longer to observe the bubble disappearing.

![RisingBubble](https://user-images.githubusercontent.com/42167513/191073924-f34db3db-4bc3-4898-b19a-b128ac36fa32.gif)

Figure: Numerical simulation of dissolution of a rising gas bubble.