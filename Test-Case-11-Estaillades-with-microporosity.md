In this test case, which corresponds to section 5.11 of the users manual, simpleDBSFoam is used to calculate the permeability of a 60^3 voxels micro-CT image that includes microporosity (subvolume of Estaillades). Microporosity is defined by a porosity lower than 1 and a permeability coefficient. These values are defined in '0/eps' (inverse of porosity) and '0/Kinv' (inverse of permeability). The 'runCase.sh' script calculate the velocity  eld and the permeability.

1. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.7/tutorials/incompressible/simpleDBSFoam/est_subvol`.

2. Run the case with `./runCase.sh`

3. Figure: Porosity field for Estaillades subvolume.