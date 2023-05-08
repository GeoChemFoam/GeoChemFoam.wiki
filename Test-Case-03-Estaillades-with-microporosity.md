** Not updated for latest version GeoChemFoam-5.0 **

In this test case, simpleDBSFoam is used to calculate the permeability of a 150^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in the 'initCase.sh' script and are used to build two fiels, '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability) that define their values for each grid block. The 'runCaseFlow.sh' script calculate the velocity field and the permeability.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/incompressible/simpleDBSFoam/estsubvolDBS $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/estsubvolDBS`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/incompressible/simpleDBSFoam/estsubvolDBS`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and mesh it by running the `./createMesh` script. This is a bash script that runs various openfoam and python modules to create a mesh from the input image. The image is 500<sup>3</sup> voxels with resolution 4 microns and with 3 different phase (1, 2 and 3) corresponding to three different porosities (1, 0.35, 0.0001) and three different permeability (1e13 1.82e-15 1e-20). Note that the porosity and permeability of the solid cannot be zero (division by 0), so they are replaced by small numbers. The permeability of the pores (Stokes phase) is defined as a large number.  A 200<sup>3</sup> is selected. The image is padded by 4 voxels at the inlet and outlet to apply cyclic boundary condition. First a background mesh of size 100<sup>3</sup>+padding is created (resolution 8 microns). The image is read and field eps for local porosity and Kinv for inverse of permeability are created by binning their higher resolution values. Then, the mesh is refined around the interface between two different porous phase (i.e solid, pores and micro-porous phases). The maximum resolution is the 4 microns.The centers of each cell is calculated so that the value of eps and Kinv for the cells that have been refined can be obtained from the higher resolution image. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../estsubvolDBS/* $GCFOAM_RUNS/estsubvolDBS/.`

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Estmesh.png)

4. The `./runCaseFlow.sh` solves the Darcy-Stokes-Brinkman equation to calculate the streamlines. The permeability is then calculated using the 'processPoroPerm' utility.  If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../estsubvolDBS/* $GCFOAM_RUNS/estsubvolDBS/.`

![Estaillades streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estStream.png)

```
cat poroPerm.csv
time poro perm Lpore Re UD
0 0.253313 6.07285e-15 4.37938e-07 1.0499e-05 6.07285e-06
```
