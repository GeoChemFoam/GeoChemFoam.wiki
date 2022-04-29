In this test case, which corresponds to section 5.8 of the users manual, we simulate the dissolution of a rising gas bubble immersed in liquid. We consider a domain of size 1.2 cm x 2.4 cm x 1.2 cm. A gas bubble of radius R = 2 mm is immersed in liquid. The gas is assumed to be pure, and dissolving in water with Henry's constant H = 2. The bubble is initially at equilibrium with center positioned at (0 cm, 0.3 cm,
0 cm). As the bubble rises due to buoyancy, interfacial mass transfer occurs and the gas slowly
dissolves. The script 'runCase.sh' runs the case for 0.04 s with a report interval of 0.02 s.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.5`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.5/tutorials/multiphaseTransport/interTransferFoam/risingBubble`.

3. Run the case with `./runCase.sh`

Paraview can be used to visualise the evolution of the concentration field (Fig. 11). The
colours represent the concentration of gas component and the white line the gas/liquid interface.
As it dissolves, the bubble slows down and become more circular. The simulation was stopped
at t=0.04 s, but can be run for longer to observe the bubble disappearing.

Figure: Numerical simulation of dissolution of a rising gas bubble.

5. Save the results in your docker data volume `cp -r ../ ~/data/`

6. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

7. Visualise them in paraview: see Paraview tutorial 
