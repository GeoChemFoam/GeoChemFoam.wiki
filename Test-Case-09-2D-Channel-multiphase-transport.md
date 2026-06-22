This test case is an example of how to compute an interface transfer coefficient at phase equilibrium. For this, we consider a 2D microchannel of size 800x100 microns with thin film deposition.
The fluids considered here are air (density = 1 kg/m^3,  viscosity = 18 microPa.s) and ethanol (density = 789 kg/m3, viscosity = 1.2 mPa.s), and the interfacial tension is equal to 20 mN/m. The top and bottom
boundaries are wall conditions with a fixed contact angle of 20 degrees. The domain is initially filled with ethanol and we inject air from the left boundary with a constant velocity U = 0:4 m/s while fixing the pressure on the right boundary. These flow parameters correspond to a capillary number of 2.4x10^-2. In addition to this, the gas phase carries a species T with a concentration C = 1 kg/m^3. The diffusivity of T in the gas and liquid phases is Dg = Dl = 2x10-7 m^2/s, which corresponds to Pe = 100, and the Henry coefficient H is assumed to be equal to 0.1. The initial concentration of contaminant in the liquid phase is set to zero.
The thickness h of the deposited film on the walls is given by the semi-empirical Taylor's
law proposed h/R = (1.34Ca^(2/3))/(1+3.35Ca^2/3), where R is the radius of the microchannel. This corresponds to h = 4.5 micron. To capture accurately the thin film, we use a grid with constant size  x = 4 micron in the x-direction and local refinement in the y-direction near the wall with  ymin = 0.6 micron on the wall and  ymax = 4 micron at the center of the channel. The full grid includes 200x40 cells.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/multiphaseTransport/interTransportFoam/channelMultiphaseTransport $GCFOAM_RUNS/.`

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/channelMultiphaseTransport`. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphaseTransport/interTransportFoam/channelMultiphaseTransport` . You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. Create the mesh using the `./createMesh.sh` script. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../channelMultiphaseTransport/* $GCFOAM_RUNS/channelMultiphaseTransport/.`

![channelMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/channelMesh.png)
Fig 1. Mesh for channel multiphase transport. The paraview filter 'Reflect' was used to represent the symmetrical boundary condition at the top.

4. Initialise the simulation by running the `./initCase.sh` script. This script defines the fluid and flow properties, and initialise the phase volume fraction. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../channelMultiphaseTransport/* $GCFOAM_RUNS/channelMultiphaseTransport/.`

![channel0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/channel0.png)
Fig 2. Initial phase saturation for channel multiphase transport. The paraview filter 'Reflect' was used to represent the symmetrical boundary condition at the top.

5. Run the case with `./runCase.sh`. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../channelMultiphaseTransport/* $GCFOAM_RUNS/channelMultiphaseTransport/.`

![channel0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/channelC.png)
Fig 3. Species concentration at t=0.0025 s for channel multiphase transport. The paraview filter 'Reflect' was used to represent the symmetrical boundary condition at the top.

6. Run the `./processCase.sh` script. This script calculates the concentration of species (kmol/m3) in each phase and the interface flux (kmol/m2/s).

```
cat Species_phaseConc.csv
time T1 T2
0 0 0
0.0001 8.94656e-123 1.19189e-37
0.0002 1.96231e-53 1.35794e-14
0.0003 0.15481 0.00011151
0.0004 0.942565 0.00196229
0.0005 0.972469 0.00348217
0.0006 0.978011 0.00539058
0.0007 0.979864 0.00788225
0.0008 0.980965 0.0112603
0.0009 0.981794 0.0160892
0.001 0.982467 0.0232109
0.0011 0.983034 0.0337009
0.0012 0.983519 0.0552019
0.0013 0.987016 0.0894076
0.0014 0.98893 0.0964056
0.0015 0.989685 0.0971283
0.0016 0.990761 0.097483
0.0017 0.991848 0.0977673
0.0018 0.992849 0.0980186
0.0019 0.993749 0.0982458
0.002 0.99455 0.0984512
0.0021 0.995262 0.0986366
0.0022 0.995893 0.0988036
0.0023 0.996449 0.0989535
0.0024 0.996938 0.0990877
0.0025 0.997367 0.0992073
```
```
cat interfaceFlux.csv
 time phi
0 0
0.0001 6.60692e-114
0.0002 5.11786e-45
0.0003 0.000677453
0.0004 0.00405257
0.0005 0.00359571
0.0006 0.0025747
0.0007 0.00196732
0.0008 0.00159102
0.0009 0.00133719
0.001 0.00115436
0.0011 0.00101595
0.0012 0.000907184
0.0013 0.000491418
0.0014 0.000100276
0.0015 3.68427e-05
0.0016 2.71581e-05
0.0017 2.34822e-05
0.0018 2.11219e-05
0.0019 1.91267e-05
0.002 1.72903e-05
0.0021 1.55863e-05
0.0022 1.40016e-05
0.0023 1.25314e-05
0.0024 1.11733e-05
0.0025 9.9254e-06
```