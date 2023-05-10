** Not updated for latest version GeoChemFoam-5.0 **

This test case  simulate  the  instantaneous  homogeneous  bimolecular  reaction  A+B→AB  in  a  2D grainstone micromodel.  The chemical system is described in ’constant/phreeqcReactions’.  The geometry is defined in an stl image in ’constant/triSurface’, and the pore-space is meshed using the OpenFOAM snappyHexMesh  by running the ’initCase.sh’ script.

1. Navigate to the correct tutorial `cd $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportFoam/2DGrainstoneBimolecular/` and copy it into 'runs' `cp -r ../2DGrainstoneBimolecular $GCFOAM_RUNS/`. 

2. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. The image is given in the stl format and it's total size is 1mmx0.6mmx0.1mm. A 1mmx0.5mmx0.01mm subdomain is selected and a cartesian mesh of size 600x300x1 is used to mesh it. If more than 1 processor is used, the mesh is decomposed. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check the outline of the blockMesh (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodel/* $GCFOAM_RUNS/micromodel/.`

![Grainstones STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstonesSTL.png)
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