This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The geometry and fluid properties are described in Maes et al 2022.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6` The geometry and fluid properties are described in Maes et al 2022. The script 'initCase.sh' set and mesh the domain with a uniform grid of size (268 150 20). The value of the epsilon (porosity) fields describing the solid phase are then extracted from the h5 file 'calcitePost.h5' present in the folder. 

2. Navigate to the correct tutorial folder: `cd ~works/GeoChemFoam-4.6/tutorials/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost`.

3. The script './initCaseAMR.sh' creates the same geometry but using an adaptive mesh based on the solid surface. A (134 75 10) grid is created, the epsilon field is extracted from the h5 file, with values average in each grid blocks. Then, every cell for
which epsilon has a value between 0.01 and 1 is refined.

4. The scripts 'runCase0.sh' and 'runCaseAMR0.sh' calculate the initial steady-state velocity and concentration in the domain for the cases with and without AMR.

5. The evolution of the mineral shape and acid concentration can be observed using paraview (see paraview tutorial). We observe that the mesh deforms as the calcite dissolves.

6. Save the results in your docker data volume `cp -r ../ ~/data/`

7. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

8. Visualise them in paraview: see Paraview tutorial 