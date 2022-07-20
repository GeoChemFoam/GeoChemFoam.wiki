This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The case is presented with and without adaptive mesh refinement (AMR). The geometry and fluid properties are described in Maes et al, frontier in Earth Science, 2022.

1. Go to your run directory by typing `cd $GCFOAM_RUNS`.

2. Choose the correct tutorial, copy it into 'runs' `cp -r $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost .`  and go into it `cd 3DcalitePost`

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script. This is a shell script that runs various openfoam and python modules to create a mesh from the input image. The image is 500<sup>3</sup> voxels with 3 different phase (1, 2 and 3) corresponding to three different porosities (1, 0.35, 0.0001) and three different permeability (1e13 1.82e-15 1e-20). Note that the porosity and permeability of the solid cannot be zero (division by 0), so they are replaced by small numbers. The permeability of the pores (Stoke phase) is defined as a large number.  A 150<sup>3</sup> is selected. The image is padded by 4 voxels at the inlet and outlet to apply cyclic boundary condition. First a background mesh of size 75<sup>3</sup>+padding is created (resolution 8 microns). The image is read and field eps for local porosity and Kinv for inverse of permeability are created by binning their higher resolution values. Then, the mesh is refined around the interface between two different porous phase (i.e solid, pores and micro-porous phases). The centers of each cell is calculated so that the value of eps and Kinv for the cells that have been refined can be obtain from the higher resolution image.

![Estaillades Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/estMesh.png)

4. The scripts 'runCase0.sh' calculates the initial steady-state velocity and concentration in the domain. `./runCase0.sh`

5. The scripts 'runCase.sh' runs the simulation until t=4000 s and calculate the evolution of porosity and permeability using the processPoroPerm utility `./runCase.sh`

6. The evolution of the mineral shape and acid concentration can be observed using paraview (see paraview tutorial). We observe that the mesh deforms as the calcite dissolves (Fig 1).

![Calcite Dissolution](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/CalcitePostDissolution.png)

Fig. 1: Numerical simulation of the dissolution of a calcite post in acidic water using the DBS method