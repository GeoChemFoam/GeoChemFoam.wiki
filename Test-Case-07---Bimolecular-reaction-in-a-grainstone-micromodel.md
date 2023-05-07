** Not updated for latest version GeoChemFoam-5.0 **

This test case  simulate  the  instantaneous  homogeneous  bimolecular  reaction  A+B→AB  in  a  2D grainstone micromodel.  The chemical system is described in ’constant/phreeqcReactions’.  The geometry is defined in an stl image in ’constant/triSurface’, and the pore-space is meshed using the OpenFOAM snappyHexMesh  by running the ’initCase.sh’ script.

1. Navigate to the correct tutorial `cd $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportFoam/2DGrainstoneBimolecular/` and copy it into 'runs' `cp -r ../2DGrainstoneBimolecular $GCFOAM_RUNS/`. 

3. Run the 'initCase.sh' script `./initCase.sh`

Initially, the domain is filled with species A with concentration c0=1 kmol/m^3. At t=0, we
introduce from the left boundary the species B with concentration c0 and constant velocity u=
0.1 mm/s. The diffusion coefficient of all species in the domain is equal to D = 10^-9 m^2/s.
Then, the script 'runCaseFlow.sh' calculate the flow field using the OpenFOAM simpleFoam solver, and then calculate the porosity and permeability using the processPoroPerm utility. The results are written in a 'poroPerm.csv' file.

4. `./runCaseFlow.sh`

Finally, run the script 'runCaseReactiveTransport.sh' to solve the reactive transport problem from 0 to 4 s, and the average concentration in the domain are calculated and written in 'A conc.csv', 'B conc.csv' and 'AB conc.csv'.

5. `./runCaseReactiveTransport.sh`

![Bimolecular](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/singlePhaseBimolecularReaction.gif)

Figure 1: Evolution of concentration of AB during Bimolecular reaction in a 2D micromodel