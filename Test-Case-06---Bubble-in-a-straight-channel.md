This test case is an example of the speed-up that can be obtained when using interOSFoam at low capillary number. For this, we consider a 2D straight channel of size 600 x 100 microns. The fluid considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol ( density = 789 kg/m^3,  viscosity = 1.2 mPa.s), and the interfacial tension  is equal to 20 mN/m. The top and bottom boundaries are wall conditions with  fixed contact angle of 0 degrees. The bubble is initialised as a rectangle of length L = 200 microns and width 100 microns, at a position x = 20 microns from the left boundary, and is relaxed until capillary equilibrium. Then, at t=0, we inject from the left boundary ethanol at constant velocity U=0.167 mm/s. The simulation is run until t=0.04 s, at a constant time-step  t = 4x10^-5 s and a capillary relaxation time-step of  5x10^-8 s.

1. Choose the correct tutorial and copy it into 'runs': `cp -r ~/works/GeoChemFoam-4.8/tutorials/multiphase/interOSFoam/BubbleChannelCa10-5 ~/works/GeoChemFoam-4.8/runs/.`

2. Navigate to the correct folder: `cd ~/works/GeoChemFoam-4.8/runs/BubbleChannelCa10-5`.

3. Run the case with `./runCase.sh`

4. Each time-step corresponds to 800 capillary relaxation steps. However, they converge well
before that. The number of relaxation steps can be extracted from the log file using `./writeStep` and plotted using MATLAB. The relaxation steps converge in an average of 27, providing a speed-up of approximatively 30x.

Figure: Air bubble in a 2D straight channel at t=0.04s.
