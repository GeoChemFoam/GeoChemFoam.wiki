In this test case, we simulate the dissolution of a rising gas bubble immersed in liquid. We consider a domain of size 1.2 cm x 2.4 cm x 1.2 cm. A gas bubble of radius R = 2 mm is immersed in liquid. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 2. The bubble is initially at equilibrium with center positioned at (0 cm, 0.3 cm,
0 cm). As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly
dissolves. The script 'runCase.sh' runs the case for 0.04 s with a report interval of 0.02 s.

1. Choose the correct tutorial and copy it into 'runs': `cp -r ~/works/GeoChemFoam-4.7/tutorials/multiphaseTransport/interTransferFoam/risingBubble ~/works/GeoChemFoam-4.7/runs/.`

2. Navigate to the correct folder: `cd ~/works/GeoChemFoam-4.7/runs/risingBubble`.

2. Run the case with `./runCase.sh`

3. Paraview can be used to visualise the evolution of the concentration field (Fig. 11). The
colours represent the concentration of gas component and the white line the gas/liquid interface.
As it dissolves, the bubble slows down and become more circular. The simulation was stopped
at t=0.04 s, but can be run for longer to observe the bubble disappearing.

Figure: Numerical simulation of dissolution of a rising gas bubble.