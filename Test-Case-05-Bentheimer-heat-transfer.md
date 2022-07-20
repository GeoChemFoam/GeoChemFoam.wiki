In this test case, supercritical CO2 is injected through a Bentheimer micro-CT image at a temperature T0, while the rock is heated at a temperature T1 represented by constant boundary condition on all sides apart from the inlet and outlet. The application simpleDBSFoam os used to calculate the velocity field and heatTransportSimpleFoam is used to solve the temperature map with convection and conduction in the fluid and conduction in the solid. 

1. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.7/tutorials/heatTransfer/heatTransportSimpleFoam/Bentheimer ~/works/GeoChemFoam-4.7/runs/.`. 

2. Navigate to the correct folder `cd ~/works/GeoChemFoam-4.7/runs/Bentheimer`.

3. The domain is meshed using the 'initCaseLMR.sh' script. `./initCaseLMR`.

The image is 412x400x400 voxels with a resolution of 5 microns and is located in the 'constant/triSurface' folder, The first 12 voxels in the x direction corresponds to the injection zone. To save on computational time, we consider a maximum resolution of 10 microns for these tutorials. The image is meshed with a two-level grid with local refinement around the solid surface.

4. Flow and heat transfer are then solved using the 'runCase.sh' script. `./runCase.sh`.

First, the velocity field is solved using simpleDBSFoam, and then the temperature using heatTransportSimpleFoam. The new velocity, pressure and temperature are copied in the '0' folder. The temperature in the domain can be observed using paraview.

Figure: The temperature map during conjugate heat transfer in Bentheimer micro-CT image. The image has been cropped to exclude the injection zone and the temperature is shown on two clips located in the middle of the image in the y and z direction.

The 'runCase.sh' script also uses the 'processHeatTransfer' utilities to calculate the heat transfer coefficient between solid and fluid. The coefficient is written in 'HT.csv' and we find 2.6x10^-3 m/s.