In this test case, simpleDBSFoam is used to calculate the permeability of a 60^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability). The 'runCase.sh' script calculate the velocity field and the permeability.

1. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.7/tutorials/incompressible/simpleDBSFoam/est_subvol ~/works/GeoChemFoam-4.7/runs/.`. 

2. Navigate to the correct folder `cd ~/works/GeoChemFoam-4.7/runs/est_subvol`.

3. Run the case with `./runCase.sh`

4. Figure: Porosity field for Estaillades subvolume.