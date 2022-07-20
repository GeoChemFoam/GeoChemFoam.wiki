In this test case, simpleDBSFoam is used to calculate the permeability of a 150^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in the 'initCase.sh' script and are used to build two fiels, '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability) that define their values for each grid block. The 'runCaseFlow.sh' script calculate the velocity field and the permeability.

1. Go to your run directory by typing `cd $GCFOAM_RUNS`.

2. Choose the correct tutorial, copy it into 'runs' `cp -r $GCFOAM_TUTORIALS/incrompressible/simpleDBSFoam/estsubvolDBS .`  and go into it `cd estsuvolDBS`

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script. Note: This is a shell script that runs various openfoam and python modules to create a mesh from the input image. First a background mesh with a lower resolution is created. The mesh is padded on each at the inlet and outlet to apply cyclic boundary condition. The image is read and field eps and Kinv are created by binning their higher resolution values. Then, the mesh is refined around the interface between two different porous phase (i.e solid, pores and micro-porous phases). The centers of each cell is calculated so that the value of eps and Kinv for the cells that have been refined can be obtain from the higher resolution image.

