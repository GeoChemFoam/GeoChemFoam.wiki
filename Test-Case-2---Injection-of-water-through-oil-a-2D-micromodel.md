This test case considers multiphase flow in a 2D micromodel. The image can be found in the '$GCFOAM_IMG/raw directory with the name HM12_2_4. The domain is of size 1.8cm by 1.8 cm. The two fluids are water (density = 1000 kg/m^3, viscosity = 1 mPa.s) and oil (density = 750 kg/m^3, viscosity=1.5 mPa.s). The surface tension is set equal to 30 mN/m. The pore walls are set to be oil-wet with a contact angle of 45 degrees. The domain is initially filled with 25% water and 75% oil and we inject water from the left boundary with a flow rate of 3.5e-8 m3/s, which corresponds to a capillary number of ~ 10^-3.

1. Go to your run directory by typing cd $GCFOAM_RUNS.

2. Choose the correct tutorial and copy it into 'runs': `cp -r ~/works/GeoChemFoam-4.8/tutorials/multiphase/interFoam/2Dmicromodel .`

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script. The 'initCase.sh' script meshes the domain with a 300 by 300 uniform grid, which is then snapped onto the pore surface using snappyHexMesh. `initCase.sh`

3. The 'runCaseSPFlow.sh' runs a single-phase flow simulation and calculate absolute permeability. `runCaseSPFlow.sh

4. The 'runcaseTPFlow.sh' script runs a two-phase flow simulation and calculate relative permeability