In this example, we investigate interface transfer and chemical reactions during dissolution of a CO2 gas bubble in a pore cavity. The geometry is a 6mm x 1mm x 1mm channel, with a 2mm x 2mm x 1mm x cavity in the middle. The domain is meshed using a 2D uniform
grid with resolution of 100 microns. Initially, CO2 gas is trapped in the cavity and the rest is filled
with water. The system contains 6 species (H2O, H+, OH-, CO2, CO3(2-) and HCO3-). Each species with the exception of H2O is dilute in the aqueous phase. The gas phase is pure CO2. At t=0, we inject pure water at pH=7 from the left boundary at a flow rate of 1 mL/min. In order to save on computational time, this example is done with diffusion coefficient two orders of magnitude larger than is typical for species in water. The script runCase.sh runs the case for 0.5 s with a report interval of 40 microseconds.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransferFoam/2DCavity/` and copy it into 'runs' `cp -r ../2DCavity/ $GCFOAM_RUNS/.`. 

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/2DCavity`. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransferFoam/2DCavity/` . You will then need to copy the case and the result to the 'runs' directory after each step for visualisation.

2. Run the `./createMesh.sh` script to define the domain and mesh it. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2DCavity/* $GCFOAM_RUNS/2DCavity/`

![cavity Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityMesh.png)
Fig. 1 Mesh for dissolution of a CO2 bubble in a cavity.

3. Run the `./initCase0.sh` script to define the fluid properties and initialise the bubble. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../2DCavity/* $GCFOAM_RUNS/2DCavity/`

![cavity init](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityInit.png)
Fig. 2 Initialisation for dissolution of a CO2 bubble in a cavity.

4. Run the `./runCase0.sh`. This script uses interGCFoam to set the bubble to capillary equilibrium. To check if the bubble is at equilibrium, look up the end of the interGCFoam0.out file `tail -n 22 interGCFoam0.out`. If the bubble is at capillary equilibrium, the last pc Initial Residual will be lower than 1e-4.

If the bubble is not at equilibrium, increase the TotalTime and re-run runCase0.sh until it reaches equilibrium. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../2DCavity/* $GCFOAM_RUNS/2DCavity/`

![cavity0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavity0.png)
Fig. 4 Equilibrated bubble at T=0 for dissolution of a CO2 bubble in a cavity.

5. Run the `./initCaseRT.sh` script. This script defines the fluid and species properties for the transport simulation. The concentration of CO2 in the bubble is set to rhog/Mw. The concentration of all other species is set to 0. The concentration of species in water are defined in the script.

![cavityRT0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.png)
Fig. 5 Concentration of CO2 and H+ at T=0 during dissolution of a CO2 bubble in a cavity.

6. Run the `./runCaseRT.sh` script to run the transport simulation up to t=0.2s. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../2DCavity/* $GCFOAM_RUNS/2DCavity/`
 
![cavityRT0.2](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.2.png)
Figure 6: Concentration of CO2 and H+ at T=0.2s during dissolution of a CO2 bubble in a cavity.

7. Modify the script 'runCaseRT.sh' to set TotalTime=0.4 and re-run the `./runCaseRT.sh` script to run the transport simulation up to t=0.4s. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../2DCavity/* $GCFOAM_RUNS/2DCavity/`
 
![cavityRT0.4](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/cavityRT0.4.png)
Figure 7: Concentration of CO2 and H+ at T=0.4s during dissolution of a CO2 bubble in a cavity.

8. Run the `./processRT.sh` script. This script calculate the phase saturation.
```
cat sat.csv
time sat1 sat2
0 0.62 0.38
0.01 0.622615 0.377385
0.02 0.624974 0.375026
0.03 0.627109 0.372891
0.04 0.629064 0.370936
0.05 0.630873 0.369127
0.06 0.632561 0.367439
0.07 0.634144 0.365856
0.08 0.635642 0.364358
0.09 0.637072 0.362928
0.1 0.638443 0.361557
0.11 0.639754 0.360246
0.12 0.64101 0.35899
0.13 0.642212 0.357788
0.14 0.643365 0.356635
0.15 0.644469 0.355531
0.16 0.645519 0.354481
0.17 0.646523 0.353477
0.18 0.647487 0.352513
0.19 0.648417 0.351583
0.2 0.64932 0.35068
0.21 0.650202 0.349798
0.22 0.651062 0.348938
0.23 0.651904 0.348096
0.24 0.65273 0.34727
0.25 0.653539 0.346461
0.26 0.654335 0.345665
0.27 0.655119 0.344881
0.28 0.655893 0.344107
0.29 0.656658 0.343342
0.3 0.657417 0.342583
0.31 0.65817 0.34183
0.32 0.658914 0.341086
0.33 0.659648 0.340352
0.34 0.660373 0.339627
0.35 0.66109 0.33891
0.36 0.661796 0.338204
0.37 0.662493 0.337507
0.38 0.663181 0.336819
0.39 0.663858 0.336142
0.4 0.664524 0.335476
```
```
cat CO2_phaseConc.csv
0 0.000402913 0.0418426
0.01 0.000526238 0.0419192
0.02 0.000638276 0.0419915
0.03 0.000741379 0.0420536
0.04 0.000837948 0.0421063
0.05 0.000929072 0.0421518
0.06 0.00101611 0.0421903
0.07 0.00109973 0.0422225
0.08 0.00118054 0.0422496
0.09 0.00125911 0.0422726
0.1 0.00133572 0.0422919
0.11 0.00141033 0.0423077
0.12 0.00148292 0.0423203
0.13 0.00155329 0.0423303
0.14 0.00162136 0.0423385
0.15 0.00168696 0.0423452
0.16 0.00174994 0.0423502
0.17 0.00181032 0.0423543
0.18 0.00186824 0.0423581
0.19 0.00192391 0.0423618
0.2 0.00197764 0.0423657
0.21 0.0020278 0.0423689
0.22 0.0020783 0.0423734
0.23 0.00212755 0.042378
0.24 0.00217573 0.0423825
0.25 0.00222297 0.0423867
0.26 0.0022694 0.0423906
0.27 0.00231511 0.0423943
0.28 0.00236021 0.0423979
0.29 0.00240478 0.0424013
0.3 0.00244891 0.0424046
0.31 0.00249265 0.0424078
0.32 0.00253598 0.0424105
0.33 0.0025789 0.0424127
0.34 0.00262138 0.0424146
0.35 0.00266343 0.0424161
0.36 0.00270502 0.0424172
0.37 0.00274609 0.042418
0.38 0.00278662 0.0424186
0.39 0.00282658 0.0424189
0.4 0.00286592 0.042419
```
```
cat H+_phaseConc.csv
0 9.97413e-08 4.89122e-17
0.01 3.87095e-06 2.7422e-14
0.02 4.71622e-06 3.51832e-14
0.03 5.45477e-06 3.6233e-14
0.04 6.12337e-06 3.69624e-14
0.05 6.74143e-06 3.81987e-14
0.06 7.32262e-06 3.94298e-14
0.07 7.87474e-06 3.99769e-14
0.08 8.40318e-06 4.06915e-14
0.09 8.91222e-06 4.24117e-14
0.1 9.40436e-06 4.46931e-14
0.11 9.88134e-06 4.74834e-14
0.12 1.03444e-05 5.03882e-14
0.13 1.0794e-05 5.24652e-14
0.14 1.12308e-05 5.36296e-14
0.15 1.16548e-05 5.48021e-14
0.16 1.20664e-05 5.57624e-14
0.17 1.24661e-05 5.65095e-14
0.18 1.28544e-05 5.74716e-14
0.19 1.32322e-05 5.85588e-14
0.2 1.36005e-05 5.97538e-14
0.21 1.39561e-05 6.09219e-14
0.22 1.43079e-05 6.19703e-14
0.23 1.46528e-05 6.29414e-14
0.24 1.49915e-05 6.39449e-14
0.25 1.53246e-05 6.49255e-14
0.26 1.56525e-05 6.58476e-14
0.27 1.59757e-05 6.67628e-14
0.28 1.62944e-05 6.73913e-14
0.29 1.66091e-05 6.85102e-14
0.3 1.692e-05 6.97798e-14
0.31 1.72275e-05 7.13632e-14
0.32 1.75315e-05 7.2976e-14
0.33 1.78322e-05 7.47684e-14
0.34 1.81297e-05 7.6506e-14
0.35 1.84239e-05 7.84633e-14
0.36 1.87148e-05 7.65004e-14
0.37 1.90025e-05 8.84405e-14
0.38 1.92867e-05 8.17162e-14
0.39 1.95675e-05 8.43699e-14
0.4 1.98449e-05 8.57687e-14
```