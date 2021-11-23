This test case is an example of how to compute an interface transfer coefficient at phase equilibrium and corresponds to section 5.6 of the users manual. For this, we consider a 2D microchannel of size 800x100 microns with thin film deposition.
The fluids considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol (density = 789 kg/m3, viscosity = 1.2 mPa.s), and the interfacial tension is equal to 20 mN/m. The top and bottom
boundaries are wall conditions with a fixed contact angle of 20 degrees. The domain is initially filled with ethanol and we inject air from the left boundary with a constant velocity U = 0:4 m/s while fixing the pressure on the right boundary. These flow parameters correspond to a capillary number of 2.4x10^-2. In addition to this, the gas phase carries a species T with a concentration C = 1 kg/m^3. The diffusivity of T in the gas and liquid phases is Dg = Dl = 2x10-7 m^2/s, which corresponds to Pe = 100, and the Henry coefficient H is assumed to be equal to 0.1. The initial concentration of contaminant in the liquid phase is set to zero.
The thickness h of the deposited film on the walls is given by the semi-empirical Taylor's
law proposed h/R = (1.34Ca^(2/3))/(1+3.35Ca^2/3), where R is the radius of the microchannel. This corresponds to h = 4.5 micron. To capture accurately the thin film, we use a grid with constant size  x = 4 micron in the x-direction and local refinement in the y-direction near the wall with  ymin = 0.6 micron on the wall and  ymax = 4 micron at the center of the channel. The full grid includes 200x40 cells. The script runCase.sh runs the case for 2 ms with a report interval of 0.01 ms. 

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.5`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.5/tutorials/multiphaseTransport/interTransportFoam/2DthroatMultiphaseTransport`.

3. Run the case with `./runCase.sh`

4. Save the results in your docker data volume `cp -r ../ ~/data/`

5. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

6. Visualise them in paraview: see Paraview tutorial 



