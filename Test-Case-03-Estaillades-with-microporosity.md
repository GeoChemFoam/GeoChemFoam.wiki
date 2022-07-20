In this test case, simpleDBSFoam is used to calculate the permeability of a 60^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability). The 'runCase.sh' script calculate the velocity field and the permeability.

1. Go to your run directory by typing `cd $GCFOAM_RUNS`.

2. Choose the correct tutorial and copy it into 'runs' `cp -r $GCFOAM_TUTORIALS/incrompressible/simpleDBSFoam/estsubvolDBS .` 

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script