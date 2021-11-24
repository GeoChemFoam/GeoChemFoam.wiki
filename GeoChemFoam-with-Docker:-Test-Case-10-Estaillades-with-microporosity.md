In this test case, which corresponds to section 5.10 of the users manual, simpleDBSFoam is used to calculate the permeability of a 60^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability). The 'runCase.sh' script calculate the velocity  eld and the permeability.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.5`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.5/tutorials/incompressible/simpleDBSFoam/est_subvol`.

3. Run the case with `./runCase.sh`

Figure: Porosity field for Estaillades subvolume.

We obtain a permeability of 0.58 Darcy.

5. Save the results in your docker data volume `cp -r ../ ~/data/`

6. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

7. Visualise them in paraview: see Paraview tutorial 
