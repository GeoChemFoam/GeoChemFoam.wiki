In this test case, which corresponds to section 5.12 of the users manual, supercritical CO2 is injected through a Bentheimer micro-CT image at a temperature T0, while the rock is heated at a temperature T1 represented by constant boundary condition on all sides apart from the inlet and outlet. The application heatTransportSimpleFoam is used to solve the temperature map with convection and conduction in the fluid and conduction in the solid. 

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/heatTransfer/heatTransportSimpleFoam/Bentheimer`.

3. The domain is meshed using the 'initCaseLMR.sh' script. `./initCaseLMR`.

The image is 412x400x400 voxels with a resolution of 5 microns and is located in the 'constant/triSurface' folder, The first 12 voxels in the x direction corresponds to the injection zone. To save on computational time, we consider a maximum resolution of 10 microns for these tutorials. The image is meshed with a two-level grid with local refinement around the solid surface.

4. Flow and heat transfer are then solved using the 'runCase.sh' script. `./runCase.sh`.

First, the velocity field is solved using simpleDBSFoam, and then the temperature using heatTransportSimpleFoam. The new velocity, pressure and temperature are copied in the '0' folder. The temperature in the domain can be observed using paraview.

Figure: The temperature map during conjugate heat transfer in Bentheimer micro-CT image. The image has been cropped to exclude the injection zone and the temperature is shown on two clips located in the middle of the image in the y and z direction.

The 'runCase.sh' script also uses the 'processHeatTransfer' utilities to calculate the heat transfer coefficient between solid and fluid. The coefficient is written in 'HT.csv' and we find 2.6x10^-3 m/s.

5. Save the results in your docker data volume `cp -r ../ ~/data/`

6. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

7. Visualise them in paraview: see Paraview tutorial 


