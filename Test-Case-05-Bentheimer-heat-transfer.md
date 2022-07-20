In this test case, supercritical CO2 is injected through a Bentheimer micro-CT image at a temperature T0, while the rock is heated at a temperature T1 represented by constant boundary condition on all sides apart from the inlet and outlet. The application simpleDBSFoam os used to calculate the velocity field and heatTransportSimpleFoam is used to solve the temperature map with convection and conduction in the fluid and conduction in the solid. 

1. Go to your run directory by typing `cd $GCFOAM_RUNS`.

2. Choose the correct tutorial, copy it into 'runs' `cp -r $GCFOAM_TUTORIALS/heatTransfer/heatTransportSimpleFoam/Bentheimer .`  and go into it `cd Bentheimer`

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script. This is a shell script that runs various openfoam and python modules to create a mesh from the input image. The image is 400<sup>3</sup> voxels with resolution 5 microns. A 200<sup>3</sup> is selected. The image is padded by 4 voxels at the inlet and outlet. First a background mesh of size 100<sup>3</sup>+padding is created (resolution 10 microns). The image is read and field eps for local porosity and Kinv for inverse of permeability are created by binning their higher resolution values. Then, the mesh is refined around the interface between two different porous phase (i.e solid, pores and micro-porous phases). The centers of each cell is calculated so that the value of eps and Kinv for the cells that have been refined can be obtained from the higher resolution image.

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estMesh.png)

4. The 'runCaseFlow.sh' solves the Darcy-Stokes-Brinkman equation to calculate the streamlines. The permeability is then calculated using the 'processPoroPerm' utility

![Estaillades streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estStream.png)

```
cat poroPerm.csv
time poro perm Lpore Re UD
0 0.253313 6.07285e-15 4.37938e-07 1.0499e-05 6.07285e-06
```