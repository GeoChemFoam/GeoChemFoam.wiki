** Not updated for latest version GeoChemFoam-5.0 **

This test case is an example of the speed-up that can be obtained when using interOSFoam at low capillary number. Detailed methods on this operator splitting solver can be found in [here](https://arxiv.org/abs/2105.10576). For this test case, we consider a 2D straight channel of size 600 x 100 microns. The fluid considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol ( density = 789 kg/m^3,  viscosity = 1.2 mPa.s). The interfacial tension  is equal to 20 mN/m. The top and bottom boundaries are wall conditions with a fixed contact angle of 0 degrees. The bubble is initialised as a rectangle of length L = 200 microns and width 100 microns, at a position x = 20 microns from the left boundary, and is relaxed until capillary equilibrium. Then, at t=0, we inject from the left boundary ethanol at constant velocity U=0.167 mm/s. The simulation is run until t=0.04 s, at a constant time-step of t = 4x10^-5 s and a capillary relaxation time-step of  5x10^-8 s.

1. Navigate to the tutorial directory `cd $GCFOAM_TUTORIALS/multiphase/interOSFoam/BubbleChannelCa10-5/`. In this tutorial the case is already initialised so there is no initCase.sh script. This will be updated in future versions to include the initialisation step. 

2. Create the mesh using `./createMesh.sh`

![Bubble createMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/BubbleCreateMesh.png)

3. Run `./initCase0.sh` to define the fluid properties and the initialise the bubble as a rectangle

![Bubble Init](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/BubbleInit.png)
 
4. Run `./runCase0.sh` to simulate capillary relaxation. At the end of the simulation, use 'tail' to check the last 20 lines of interOSFoam0.out. If the bubble is at equilibrium, the capillary relaxation step will have finished before reaching the maximum iteration

![Bubble createMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/BubbleInitTailpng.png)  

![Bubble createMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Bubble0.png)  

5. Run `./initCaseTP.sh` to initialise the two-phase flow simulation by defining the injection velocity

6. Run `./runCaseTPFlow.sh' to run the simulation until T=0.01 s. Copy the results into your runs folder `cp -r ../BubbleChannelCa10-5/ $GCFOAM_RUNS/`. 

5. Load the results into Paraview and [examine the mesh](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Checking-your-mesh-with-Paraview) and the change in alpha1 with time. 

![Screenshot 2022-09-18 at 11 23 24](https://user-images.githubusercontent.com/42167513/190897420-3e6e8d34-668e-46fb-bd39-52ae36d01ae6.png)
Figure: Air bubble in a 2D straight channel at t=0.04s.

Each time-step corresponds to 800 capillary relaxation steps. However, they converge well before that. 

The number of relaxation steps required for each timestep can be extracted from the log file `steps.out` and plotted using MATLAB or matplotlib. The relaxation steps converge in an average of 27, providing a speed-up of approximatively 30x.


![Screenshot 2022-09-18 at 11 32 09](https://user-images.githubusercontent.com/42167513/190897718-a4e3d82a-1203-4e33-80b9-269d2a0ff417.png)



