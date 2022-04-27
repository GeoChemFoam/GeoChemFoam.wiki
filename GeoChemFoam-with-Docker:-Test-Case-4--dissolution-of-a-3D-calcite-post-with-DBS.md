This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The geometry and fluid properties are described in Maes et al 2022.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/reactiveTransport/dissolTransportDyMFoam/3DcalcitePost`.

3. The script 'runCase.sh' run the simulation until t=1800 s and calculate the evolution of
porosity and permeability using the processPoroPerm utility. `./runCaseAMR.sh`

The evolution of the mineral shape and acid concentration can be observed using paraview (see
paraview tutorial). We observe that the mesh deforms as the calcite dissolves.

4. Save the results in your docker data volume `cp -r ../ ~/data/`

5. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

6. Visualise them in paraview: see Paraview tutorial 