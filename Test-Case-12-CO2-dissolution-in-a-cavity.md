** Not updated for latest version GeoChemFoam-5.0 **

In this example, we investigate interface transfer and chemical reactions during dissolution of a CO2 gas bubble in a pore cavity. The geometry is a 6mm x 1mm x 1mm channel, with a 2mm x 2mm x 1mm x cavity in the middle. The domain is meshed using a 2D uniform
grid with resolution of 100 microns. Initially, CO2 gas is trapped in the cavity and the rest is filled
with water. The system contains 6 species (H2O, H+, OH-, CO2, CO3(2-) and HCO3-). Each species with the exception of H2O is dilute in the aqueous phase. The gas phase is pure CO2. At t=0, we inject pure water at pH=7 from the left boundary at a flow rate of 1 mL/min. In order to save on computational time, this example is done with diffusion coefficient two orders of magnitude larger than typical for species in water. The script runCase.sh runs the case for 0.5 s with a report interval of 40 microseconds.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransferFoam/2DCavity/`. 

2. This tutorial is already meshed and initialised. Future releases will include a meshing and initialisation script. 

<img width="968" alt="Screenshot 2022-09-19 at 18 39 57" src="https://user-images.githubusercontent.com/42167513/191079597-1c6023d6-f965-4461-b808-a027223558dd.png">
Figure: initialised mesh and CO2 (alpha1). 

3. Run the case with `./runCase.sh`. Then copy the results into the runs directory `cp -r ../2DCavity/ $GCFOAM_RUNS/`

4. The figure below shows the concentration map of H+ until t=0.5 s. We see the dissolution of the gas bubble in the water creates a carbonic acid.

![2DCavity](https://user-images.githubusercontent.com/42167513/191079367-fe7af304-dc8b-4673-a057-5ddefd5923c0.gif)

Figure: Numerical simulation of multiphase reactive transport during dissolution of a CO2 gas bubble in a pore cavity