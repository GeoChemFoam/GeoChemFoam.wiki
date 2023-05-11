** Not updated for latest version GeoChemFoam-5.0 **

In this test case, we simulate the dissolution of a rising gas bubble immersed in liquid water. We consider a domain of size 1.2 cm x 2.4 cm x 1.2 cm. A gas bubble of radius R = 2 mm is immersed in liquid water. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 2. The bubble is initially at equilibrium with the center positioned at (0 cm, 0.3 cm, 0 cm). As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly dissolves. The script 'runCase.sh' runs the case for 0.04 s with a report interval of 0.02 s.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransferFoam/risingBubble2D/`

2. This case is already initialised. Future releases will include meshing with an initialisation script. 

2. Run the case with `./runCase.sh`. Then copy the results into your runs directory `cp -r ../risingBubble/ $GCFOAM_RUNS/`

3. Paraview can be used to visualise the evolution of the concentration field. The colours represent the concentration of gas component and the white line the gas/liquid interface. As it dissolves, the bubble slows down and become more circular. The simulation was stopped at t=0.04 s, but can be run for longer to observe the bubble disappearing.

![RisingBubble](https://user-images.githubusercontent.com/42167513/191073924-f34db3db-4bc3-4898-b19a-b128ac36fa32.gif)

Figure: Numerical simulation of dissolution of a rising gas bubble.