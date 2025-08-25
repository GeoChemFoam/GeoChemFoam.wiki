In this test case, simpleDBSFoam is used to calculate the permeability of a 150^3 voxels micro-CT image that includes microporosity (a subvolume of Estaillades Limestone). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in the 'createMesh.sh' script and are used to build two fields, '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability) that define their values for each grid block. The 'runCaseFlow.sh' script calculate the velocity field and the permeability. 

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/incompressible/simpleDBSFoam/est_subvol/ $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/est_subvol/`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/incompressible/simpleDBSFoam/est_subvol`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and mesh it by running the `./createMesh.sh` script. This is a bash script that runs various openfoam and python modules to create a mesh from the input image. The image is 500<sup>3</sup> voxels with resolution 4 microns and with 3 different phase (1, 2 and 3) corresponding to three different porosities (1, 0.35, 0.0001). Note that the porosity of the solid cannot be zero (division by 0), so it is replaced by a small number.  A 200<sup>3</sup> is selected. The image is padded by 4 voxels at the inlet and outlet to apply cyclic boundary condition. First a background mesh of size 50<sup>3</sup>+padding is created (resolution 16 microns). The image is read and the field eps for local porosity is created by binning their higher resolution values. Then, the mesh is refined twice around the interface between two different porous phases (i.e solid, pores and micro-porous phases), leading to a three-level mesh. The maximum resolution is 4 microns. The centers of each cell are calculated so that the value of eps for the cells that have been refined can be obtained from the higher resolution image. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../est_subvol/* $GCFOAM_RUNS/est_subvol/.`

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Estmesh.png)

4. The `./initCaseFlow.sh` prepares the case for flow simultation, including the creation of the field Kinv which define the inverse of the permeability for each grid block. For this, the permeability of the three different phases (1e13 1.82e-15 1e-20) is given. The permeability of the solid phase cannot be zero, and is instead replaced by a small number. The permeability of the pores (Stokes phase) is defined as a large number. The script also defines the pressure gradient (pressudeDrop=0.1 Pa) and the fluid viscosity (Visc=1e-6 m^2/s).

5. The `./runCaseFlow.sh` calculates the velocity field. 'simpleDBSFoam' is used to solve the Darcy-Stokes-Brinkman equation and calculate the streamlines based on the pressure gradient and boundary conditions defined in the 'initCaseFlow.sh' script. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../est_subvol/* $GCFOAM_RUNS/est_subvol/.`

![Estaillades streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estStream.png)

6. Finally, the `./processFlow.sh` script calculates the permeability using the 'processPoroPerm' utility. 

```
cat poroPerm.csv
time poro perm Lpore Re UD
0 0.22535 1.01382e-14 3.65364e-06 1.86638e-05 1.15115e-06 2.03005
```
