In this test case, supercritical CO2 is injected through the pores of a Bentheimer sandstone micro-CT image at a temperature T0, while the rock is heated at a temperature T1 represented by constant boundary condition on all sides apart from the inlet and outlet. The application simpleDBSFoam is used to calculate the velocity field and heatTransportFoam is used to solve the temperature map with convection and conduction in the fluid and conduction in the solid. 

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/heatTransfer/heatTransportFoam/Bentheimer $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/Bentheimer`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/heatTransfer/heatTransportFoam/Bentheimer `. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and mesh it by running the `./createMesh.sh` script. This is a shell script that runs various openfoam and python modules to create a mesh from the input image. The image is 400<sup>3</sup> voxels with resolution 5 microns. A 200<sup>3</sup> is selected. The image is padded by 4 voxels at the inlet and outlet. First a background mesh of size 50<sup>3</sup>+padding is created (resolution 20 microns). The image is read and the field eps for local porosity is created by binning the higher resolution values. Then, the mesh is refined around the interface between solid and pores (maximum resolution 10 microns). The centers of each cell is calculated so that the value of eps for the cells that have been refined can be obtained from the higher resolution image. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Bentheimer/* $GCFOAM_RUNS/Bentheimer/.`

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Bentheimer_Mesh.png)

Figure 1: Mesh and local porosity field for Bentheimer micro-CT image (the injection and production zones have been clipped in paraview). 

4. The `./initCaseFlow.sh` prepares the case for flow simultation. This script defines the flow rate (4.2e-9 m^3/s), the fluid viscosity (8.2e-9 m^2/s) and the Kozeny-Carman constant (1.8e12 m^(-2)). If more than one processor is used, the pressure and velocity field are decomposed on the processors.

5. The `./runCaseFlow.sh` calculates the velocity field. 'SimpleDBSFoam' is used to solve the Darcy-Stokes-Brinkman equation and calculate the streamlines based on the pressure gradient and boundary conditions defined in the 'initCaseFlow.sh' script.If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Bentheimer/* $GCFOAM_RUNS/Bentheimer/.`

![Bentheimer streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/BentheimerStreamlines.png)

Figure 2: Sreamlines for Bentheimer micro-CT image (the injection and production zones have been clipped in paraview).

6. The `./processFlow.sh` script moves the solution of simpleFoam to the '0' folder (ready for the heat transfer simulation) and calculates the permeability using the 'processPoroPerm' utility. 
```
cat poroPerm.csv
time poro perm Lpore Re UD tau
0 0.269708 2.08417e-12 3.49484e-05 6.72875 0.0042581 1.48163

```
7. The `./initCaseHeat.sh` script is then run to prepare the case to run heat transport. The simulation will use the velocity field that is now in the '0' folder (so you need to run 'processFlow.sh' before 'initCaseHeat.sh'). The solid and fluid heat conductivity kappa (in W/m/K), density rho (in kg/m^3) and specific heat capacity (in J/kg/K) are defined in the script. The initial temperature, with constant dimensionless temperature=0 on the inlet, zero gradient temperature on the outlet and constant dimensionless temperature = 1.0 on the side boundaries (the boundary condition can be changed in the 0_orig/T file) is created and decomposed in the processors if the mesh was created in parallel.

8. The `./runCaseHeat.sh` solves the temperature equation based on the velocity field calculated in step 6 and the properties defined in step 7. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Bentheimer/* $GCFOAM_RUNS/Bentheimer/.`

![Bentheimer temp](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/BentheimerT.gif)
Figure 3: Temperature map for Bentheimer micro-CT image (the injection and production zones have been clipped in paraview).

9. The `./processHeat.sh` calculate the average temperature in fluid and solid and the transfer coefficient HT between the fluid and solid using the 'processHeatTransfer' utility.
```
cat HT.csv
time Tf Ts coeff
0 1 1 10555.4
0.04 0.885784 0.928295 0.00457063
0.08 0.850382 0.896214 0.00436149
0.12 0.834624 0.881147 0.0043295
0.16 0.827614 0.874245 0.00432745
0.2 0.824529 0.871155 0.00432976
0.24 0.823184 0.869791 0.00433163
0.28 0.822599 0.869194 0.00433269
0.32 0.822346 0.868936 0.00433321
0.36 0.822236 0.868823 0.00433344
0.4 0.822188 0.868774 0.00433356
```