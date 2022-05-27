This test case  simulate  the  instantaneous  homogeneous  bimolecular  reaction  A+T→AT  in  a  2D grainstone micromodel and corresponds section 5.2 of the users manual.  The chemical system is described in ’constant/phreeqcReactions’.  The geometry is defined in an stl image in ’constant/triSurface’, and the pore-space is meshed using the OpenFOAM snappyHexMesh  bu running the ’initCase.sh’ script.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.5`

2. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.6/tutorials/reactiveTransport/reactiveTransportFoam/2DGrainstoneBimolecular ~/works/GeoChemFoam-4.6/runs/`. 

3. `cd ~/works/GeoChemFoam-4.6/runs/2DGrainstoneBimolecular` Run the 'initCase.sh' script `./initCase.sh`

Initially, the domain is filled with species A with concentration c0=1 kmol/m^3. At t=0, we
introduce from the left boundary the species T with concentration c0 and constant velocity u=
0.1 mm/s. The diffusion coefficient of all species in the domain is equal to D = 10^-9 m^2/s.
Then, the script 'runCaseFlow.sh' calculate the flow field using the OpenFOAM simpleFoam solver, and then calculate the porosity and permeability using the processPoroPerm utility. The
results are written in a 'poroPerm.csv' file.

4. `./runCaseFlow.sh`

Finally, run the script 'runCaseReactiveTransport.sh' to solve the reactive transport problem from 0 to 4 s, and the average concentration in the domain are calculated and written in 'A conc.csv', 'T conc.csv' and 'AT conc.csv'.

5. `./runCaseReactiveTransport.sh`

6. Save the results in your docker data volume `cp -r ../ ~/data/`

7. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

8. Visualise them in paraview: see Paraview tutorial 

