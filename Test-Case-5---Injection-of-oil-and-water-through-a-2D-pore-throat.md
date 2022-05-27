This test case is a benchmark case for evaluation of spurious velocities in a dynamic regime and corresponds to section 5.5 in the users manual. We consider a 2D pore throat, of dimension 100x40 micrometers. The two fluids are water (density = 1000 kg/m^3, viscosity = 1 mPa.s) and oil (density = 750 kg/m^3, viscosity=1.5 mPa.s). The surface tension is set equal to 50 mN/m. We use a uniform 50 20 uniform grid. The maximum Brackbill time-step is equal to 0.21 microseconds, so we use a maximum time-step of 0.2 microseconds. The pore walls are set to be oil-wet with a contact angle of 30 degrees. The domain is initially filled with 20% water and 80% oil and we inject water from the left boundary with a constant velocity equal 0.5 mm/s, which corresponds to a capillary number of 10^-5.

1. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/multiphase/interFoam/2Dthroat`.

2. First, the simulation is performed using standard interFoam. The script runCase.sh run the
case for 50 ms with a report interval of 0.05 ms. To run it use the command `./runCase.sh`. The script 'runCaseGCFoam.sh' will run the same test case with interGCFoam.

3. First, check that the 'system/fvSolution' file reads:
cSK 0 . 5 ;
nSK 1 ;
cPc 0.1 ;
n vspace {0.2cmg}

4. run `./delete.sh` and `./runCaseGC.sh`. The script runCaseGC.sh will perform the simulation with interGCFoam. For both case, the maximum dimensionless velocity (velocity divided by 1.5x the injection velocity) in the domain is calculated using the processMaxVelocity utility and plotted in Fig. 5. The maximum dimensionless velocity should converge to one. Although the spurious velocities are not eliminated, they are considerably reduced.

Figure: Evolution of the maximum dimensionless velocity during water drainage in oil wet
2D pore throat.