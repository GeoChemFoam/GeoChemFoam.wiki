In this example, which corresponds to section 5.10 of the users manual, we investigate interface transfer and chemical reactions during dissolution of a CO2 gas bubble in a pore cavity. The geometry is a 6mm x 1mm x 1mm channel, with a 2mm x 2mm x 1mm x cavity in the middle. The domain is meshed using a 2D uniform
grid with resolution of 100 microns. Initially, CO2 gas is trapped in the cavity and the rest is filled
with water. The system contains 6 species (H2O, H+, OH-, CO2, CO3(2-) and HCO3-). Each species with the exception of H2O is dilute in the aqueous phase. The gas phase is pure CO2. At t=0, we inject pure water at pH=7 from the left boundary at a flow rate of 1 mL/min. In order to save on computational time, this example is done with diffusion coefficient two orders of magnitude larger than typical for species in water. The script runCase.sh runs the case for 0.5 s with a report interval of 40 microseconds.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/multiphaseReactiveTransport/interReactiveTransferFoam/2DCavity`.

3. Run the case with `./runCase.sh`

The figure below shows the concentration map of CO2 and H+ at t=0.5 s. We see the dissolution of
the gas bubble in the water creates a carbonic acid.

Figure: Numerical simulation of multiphase reactive transport during dissolution of a CO2
gas bubble in a pore cavity

4. Save the results in your docker data volume `cp -r ../ ~/data/`

5. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

6. Visualise them in paraview: see Paraview tutorial 