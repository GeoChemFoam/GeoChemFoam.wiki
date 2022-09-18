This test case is an example of the speed-up that can be obtained when using interOSFoam at low capillary number. Detailed methods on this operator splitting solver can be found in [here](https://arxiv.org/abs/2105.10576). For this test case, we consider a 2D straight channel of size 600 x 100 microns. The fluid considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol ( density = 789 kg/m^3,  viscosity = 1.2 mPa.s). The interfacial tension  is equal to 20 mN/m. The top and bottom boundaries are wall conditions with a fixed contact angle of 0 degrees. The bubble is initialised as a rectangle of length L = 200 microns and width 100 microns, at a position x = 20 microns from the left boundary, and is relaxed until capillary equilibrium. Then, at t=0, we inject from the left boundary ethanol at constant velocity U=0.167 mm/s. The simulation is run until t=0.04 s, at a constant time-step of t = 4x10^-5 s and a capillary relaxation time-step of  5x10^-8 s.

1. Navigate to the tutorial directory `cd $GCFOAM_TUTORIALS/multiphase/interOSFoam/BubbleChannelCa10-5/`. In this tutorial the case is already initialised so there is no initCase.sh script. This will be updated in future versions to include the initialisation step. 

2. Run the case with `./runCase.sh`. 

4. Each time-step corresponds to 800 capillary relaxation steps. However, they converge well before that. The number of relaxation steps can be extracted from the log file using `./writeStep` and plotted using MATLAB or matplotlib. The relaxation steps converge in an average of 27, providing a speed-up of approximatively 30x.

Figure: Air bubble in a 2D straight channel at t=0.04s.
