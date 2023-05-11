** Not updated for latest version GeoChemFoam-5.0 **

In this example, we investigate interface transfer and chemical reactions during dissolution of a CO2 gas bubble in a pore cavity. The geometry is a 6mm x 1mm x 1mm channel, with a 2mm x 2mm x 1mm x cavity in the middle. The domain is meshed using a 2D uniform
grid with resolution of 100 microns. Initially, CO2 gas is trapped in the cavity and the rest is filled
with water. The system contains 6 species (H2O, H+, OH-, CO2, CO3(2-) and HCO3-). Each species with the exception of H2O is dilute in the aqueous phase. The gas phase is pure CO2. At t=0, we inject pure water at pH=7 from the left boundary at a flow rate of 1 mL/min. In order to save on computational time, this example is done with diffusion coefficient two orders of magnitude larger than typical for species in water. The script runCase.sh runs the case for 0.5 s with a report interval of 40 microseconds.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransferFoam/2DCavity/`. 

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory cd $GCFOAM_RUNS/2Dcavity. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransferFoam/2Dcavity . You will then need to copy the case in the result in the runs directory after each step for visualisation.

2. Run the `./createMesh.sh` script to define the domain and mesh it. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2Dcavity/* $GCFOAM_RUNS/`

![cavity Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityMesh.png)
Fig. 1 Mesh for dissolution of a CO2 bubble in a cavity

3. Run the `./initCase0.sh` script to define the fluid properties and initialise the bubble. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2Dcavity/* $GCFOAM_RUNS/`

![cavity init](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityInit.png)
Fig. 2 Initialisation for dissolution of a CO2 bubble in a cavity

4. Run the `./runCase0.sh`. This script use interGCFoam to set the bubble to capillary equilibrium. To check if the bubble is at equilibrium, look up the end of the interGCFoam0.out file. If the bubble is at capillary equilibrium, the last pc Initial Residual will be lower than 1e-4
![cavity tail](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cacvityTail0.png)

If the bubble is not at equilibrium, increase the TotalTime and re-run runCase0.sh unitl it reaches equilibrium. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2Dcavity/* $GCFOAM_RUNS/`

![cavity0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavity0.png)
Fig. 3 Equilibrated bubble at T=0 for dissolution of a CO2 bubble in a cavity

5. Run the `./initCaseRT.sh` script. This script define the fluid and species properties for the transport simulation. The concentration of CO2 in the bubble is set to rhog/Mw. The concentration of all other species is set to 0. The concentration of species in water are defined in the script

![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.png)
Fig. 3 Concentration of CO2 and H+ at T=0 during dissolution of a CO2 bubble in a cavity

6. Run the `./runCaseRT.sh` script to run the transport simulation up to t=0.2s. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2Dcavity/* $GCFOAM_RUNS/`
 
![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.2.png)
Figure 4: Concentration of CO2 and H+ at T=0.2s during dissolution of a CO2 bubble in a cavity

7. Modify the script 'runCaseRT.sh' to set TotalTime=0.4 and re-run the `./runCaseRT.sh` script to run the transport simulation up to t=0.4s. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2Dcavity/* $GCFOAM_RUNS/`
 
![risingBubble Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.2.png)
Figure 4: Concentration of CO2 and H+ at T=0.2s during dissolution of a CO2 bubble in a cavity

7. Run the `./processTransfer.sh` script. This script calculate the phase saturation
```
cat sat.csv
time sat1 sat2
0 0.984722 0.0152778
0.002 0.984986 0.0150139
0.004 0.985157 0.0148434
0.006 0.985294 0.0147061
0.008 0.985414 0.0145862
0.01 0.985524 0.0144762
0.012 0.985627 0.0143731
0.014 0.985724 0.014276
0.016 0.985817 0.0141831
0.018 0.985908 0.0140922
0.02 0.985997 0.0140028
0.022 0.986084 0.0139156
0.024 0.98617 0.0138298
0.026 0.986255 0.0137452
0.028 0.986339 0.0136614
0.03 0.986422 0.0135782
0.032 0.986505 0.0134955
0.034 0.986587 0.0134131
0.036 0.986669 0.013331
0.038 0.986751 0.0132491
0.04 0.986832 0.0131676
0.042 0.986914 0.0130862
0.044 0.986995 0.0130051
0.046 0.987076 0.0129244
0.048 0.987156 0.0128439
0.05 0.987236 0.0127636
0.052 0.987316 0.0126835
0.054 0.987396 0.0126035
0.056 0.987477 0.0125235
0.058 0.987557 0.0124434
0.06 0.987637 0.0123631
0.062 0.987717 0.0122829
0.064 0.987797 0.0122029
0.066 0.987877 0.0121231
0.068 0.987956 0.0120441
0.07 0.988034 0.0119658
0.072 0.988112 0.0118882
0.074 0.988189 0.0118113
0.076 0.988266 0.0117345
0.078 0.988342 0.011658
0.08 0.988419 0.0115813
0.082 0.988496 0.0115045
0.084 0.988573 0.0114275
0.086 0.98865 0.0113502
0.088 0.988727 0.0112731
0.09 0.988804 0.011196
0.092 0.988881 0.0111194
0.094 0.988957 0.0110435
0.096 0.989032 0.0109683
0.098 0.989106 0.0108938
0.1 0.98918 0.0108197
```