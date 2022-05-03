This test case is an example of the speed-up that can be obtained when using interOSFoam at low capillary number and corresponds to section 5.6 of the users guide. For this, we consider a 2D straight channel of size 600 x 100 microns. The fluid considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol ( density = 789 kg/m^3,  viscosity = 1.2 mPa.s), and the interfacial tension  is equal to 20 mN/m. The top and bottom boundaries are wall conditions with  fixed contact angle of 0 degrees. The bubble is initialised as a rectangle of length L = 200 microns and width 100 microns, at a position x = 20 microns from the left boundary, and is relaxed until capillary equilibrium. Then, at t=0, we inject from the left boundary ethanol at constant velocity U=0.167 mm/s. The simulation is run until t=0.04 s, at a constant time-step  t = 4x10^-5 s and a capillary relaxation time-step of  5x10^-8 s.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/multiphase/interOSFoam/BubbleChannelCa10-5`.

3. Run the case with `./runCase.sh`

4. Each time-step corresponds to 800 capillary relaxation steps. However, they converge well
before that. The number of relaxation steps can be extracted from the log file using `./writeStep` and plotted using MATLAB. The relaxation steps converge in an average of 27, providing a speed-up of approximatively 30x.

Figure: Air bubble in a 2D straight channel at t=0.04s.

5. Save the results in your docker data volume `cp -r ../ ~/data/`

6. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

7. Visualise them in paraview: see Paraview tutorial 
