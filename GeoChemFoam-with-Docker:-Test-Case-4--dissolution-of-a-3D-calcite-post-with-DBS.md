This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The case is presented with and without adaptive mesh refinement (AMR). The geometry and fluid properties are described in Maes et al 2022.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6` The geometry and fluid properties are described in Maes et al 2022. 

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost`.

3. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.6/tutorials/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost ~/works/GeoChemFoam-4.6/runs/`

4. Navigate to 'runs/3DcalcitePost'. `cd ~/works/GeoChemFoam-4.6/runs/3DcalcitePost`

5. The script './initImage.sh' set and mesh the domain with a uniform grid of size (268 150 20). The value of the epsilon fields describing the solid phase are then extracted from the h5 file calcitePost.h5 present in the folder. The script './initImageAMR.sh' creates the same geometry but using an adaptive mesh based on the solid surface. A (134 75 10) grid is created, the epsilon field is extracted from the h5 file, with values average in each grid blocks. Then, every cell for which epsilon has a value between 0.01 and 1 is refined. Run `initImage.sh` for a uniform grid without an adaptive mesh OR `./initImageAMR.sh` for a domain with an adaptive mesh. 

6. The scripts 'runCase0.sh' and 'runCaseAMR0.sh' calculate the initial steady-state velocity and concentration in the domain for the cases with and without AMR. `./runCase0.sh` OR `./runCaseAMR0.sh`

7. The scripts 'runCase.sh' and 'runCaseAMR.sh' run the simulation until t=4000 s and calculate the evolution of porosity and permeability using the processPoroPerm utility, for the cases with and without AMR. `./runCase.sh` OR `./runCaseAMR.sh`

8. The evolution of the mineral shape and acid concentration can be observed using paraview (see paraview tutorial). We observe that the mesh deforms as the calcite dissolves (Fig 1).

![Calcite Dissolution](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/CalcitePostDissolution.png)

Fig. 1: Numerical simulation of the dissolution of a calcite post in acidic water using the
DBS method

9. Save the results in your docker data volume `cp -r ../ ~/data/`

10. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

11. Visualise them in paraview: see Paraview tutorial 