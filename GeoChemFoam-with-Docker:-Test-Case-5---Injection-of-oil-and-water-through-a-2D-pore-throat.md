This test case is a benchmark case for evaluation of spurious velocities in a dynamic regime and corresponds to section 5.5 in the users manual. We consider a 2D pore throat, of dimension 100x40 micrometers. The two fluids are water (density = 1000 kg/m^3, viscosity = 1 mPa.s) and oil (density = 750 kg/m^3, viscosity=1.5 mPa.s). The surface tension is set equal to 50 mN/m. We use a uniform 50 20 uniform grid. The maximum Brackbill time-step is equal to 0.21 microseconds, so we use a maximum time-step of 0.2 microseconds. The pore walls are set to be oil-wet with a contact angle of 30 degrees. The domain is initially filled with 20% water and 80% oil and we inject water from the left boundary with a constant velocity equal 0.5 mm/s, which corresponds to a capillary number of 10^-5.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/multiphase/interFoam/2Dthroat`.

3. First, the simulation is performed using standard interFoam. The script runCase.sh run the
case for 50 ms with a report interval of 0.05 ms. To run it use the command `./runCase.sh`. The script 'runCaseGCFoam.sh' will run the same test case with interGCFoam.

4. First, check that the 'system/fvSolution' file reads:
cSK 0 . 5 ;
nSK 1 ;
cPc 0.1 ;
n vspace {0.2cmg}

5. run `./delete.sh` and `./runCaseGC.sh`. The script runCaseGC.sh will perform the simulation with interGCFoam. For both case, the maximum dimensionless velocity (velocity divided by 1.5x the injection velocity) in the domain is calculated using the processMaxVelocity utility and plotted in Fig. 5. The maximum dimensionless velocity should converge to one. Although the spurious velocities are not eliminated, they are considerably reduced.

Figure: Evolution of the maximum dimensionless velocity during water drainage in oil wet
2D pore throat.

6. Save the results in your docker data volume `cp -r ../ ~/data/`

7. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

8. Visualise them in paraview: see Paraview tutorial 
