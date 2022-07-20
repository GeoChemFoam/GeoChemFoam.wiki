This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The case is presented with and without adaptive mesh refinement (AMR). The geometry and fluid properties are described in Maes et al, frontier in Earth Science, 2022.

1. Go to your run directory by typing `cd $GCFOAM_RUNS`.

2. Choose the correct tutorial, copy it into 'runs' `cp -r $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost .`  and go into it `cd 3DcalitePost`

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script. This is a shell script that runs various openfoam and python modules to create a mesh from the input image. The image is 5??x??x?? voxels. First a background mesh of size ??xx??xx?? is created (resolution 8 microns). The image is read and the field eps for local porosity is created by binning their higher resolution values. Then, the mesh is refined around the interface between pores and solid. The centers of each cell is calculated so that the value of eps for the cells that have been refined can be obtained from the higher resolution image.

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estMesh.png)

4. The scripts 'runCase0.sh' calculates the initial steady-state velocity and concentration in the domain. `./runCase0.sh`

5. The scripts 'runCase.sh' runs the simulation until t=4000 s and calculate the evolution of porosity and permeability using the processPoroPerm utility `./runCase.sh`

6. The evolution of the mineral shape and acid concentration can be observed using paraview (see paraview tutorial). We observe that the mesh deforms as the calcite dissolves (Fig 1).

![Calcite Dissolution](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/CalcitePostDissolution.png)

Fig. 1: Numerical simulation of the dissolution of a calcite post in acidic water using the DBS method