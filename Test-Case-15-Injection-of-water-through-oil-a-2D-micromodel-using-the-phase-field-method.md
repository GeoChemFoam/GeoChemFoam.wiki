** Not done yet ***

This test case considers multiphase flow in a 2D micromodel using a diffuse interface (phaseField) method. The image can be found in the $GCFOAM_IMG/raw directory with the name HM12_2_4. The domain is of size 1.8cm by 1.8 cm. The two fluids are water (density = 1000 kg/m^3, viscosity = 1 mPa.s) and oil (density = 750 kg/m^3, viscosity=1.5 mPa.s). The surface tension is set to 30 mN/m. The pore walls are set to be oil-wet with a contact angle of 45 degrees. The domain is initially filled with 25% water and 75% oil and we inject water from the left boundary with a flow rate of 3.5e-8 m3/s, which corresponds to a capillary number of ~ 10<sup>-3</sup>.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/multiphase/diffInterFoam/micromodelPF $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/micromodelPF`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphase/diffInterFoam/micromodelPF`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. This is a similar script than the one use in [Test case 1](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Test-Case-1----Species-transport), but this test case is defined in 2D. The image is a A 2000x2000x10 voxel raw image with a resolution of 30 microns. A 600x600x5 box is meshed using a 300x300  2D mesh, (making the resolution 60 microns). First the image is unpacked and converted from a raw file to an stl using the 'raw2stl.py' script. A 300x300 background cartesian mesh is created and decomposed if using more than 1 processor. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check that the outline of the blockMesh matches the image boundary (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodelPF/* $GCFOAM_RUNS/micromodelPF/.`

![Micromodel STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodelSTL.png)

Figure 1: STL image and mesh outline of HM12_2_4 micromodel

4. Then the `./runSnappyHexMesh.sh` script is used to extract a mesh of the pore-space. The 'snappyHexMesh' utility is run, which snaps the background mesh to the stl image. First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality check. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodel/* $GCFOAM_RUNS/micromodel/.`

![Micromodel Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodelMesh.png)

Figure 2: The meshed pore space of HM12_2_4 micromodel.

![Micromodel mesh zoom](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodelMeshZoom.png)

Figure 3: The meshed pore space of HM12_2_4 micromodel.

5. The next step is to prepare the flow field calculation using the `./initCaseSPFlow.sh` script. A constant flow rate (3.5e-8 m3/s) and fluid viscosity (1e-6 m^2/s) are defined. If the mesh was created in parallel, the mesh is reconstructed and the velocity and pressure fields are decomposed on the processors.

6. The `./runCaseSPFlow.sh` runs a single-phase flow simulation. SimpleFoam is run to compute the flow in the pore space from the constant flow rate and viscosity defined in the './initCaseSPFlow.sh' script. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodel/* $GCFOAM_RUNS/micromodel/.`

![Micromodel velocity](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodelVel.png)

Figure 4: Streamlines in HM12_2_4 micromodel

7. The script `./processSPFlow.sh` move the results of simpleFoam to the '0' folder and calculate permeability using 'processPoroPerm'.

```
cat poroPerm.csv
time poro perm Lpore Re UD
0 0.427063 1.47315e-09 0.00016612 5.01433 0.0128909
```

8. The `./initCaseTPFlow.sh` prepares the case for two-phase flow simulation. This script defines the fluid properties and flow conditions. 25% of the domain from the inlet in the direction of the flow is filled with oil to avoid capillary end effect. The 'system/createCEquil.py' python script is used to set the phase-field C at equilibrium. If more than one processor is used, the mesh is decomposed using 'decomposePar'.

![Micromodel 0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodel0PF.png)

Figure 5: Initial phase volume fraction in HM12_2_4 micromodel.

9. The script `./runCaseTPFlow.sh` simulate two-phase flow (oil drainage) in the domain with the fluid properties and flow conditions defined in the 'initCaseTPflow.sh' script. The two-phase flow is run using 'diffInterFoam', our diffuse interface simulator based on phase-field. The process can be visualized using paraview.  If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodelPF/* $GCFOAM_RUNS/micromodelPF/.`

![Micromodel two-phase flow](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/multiphaseFlowTPPF.gif)

Figure 6: Multiphase flow in HM12_2_4 micromodel.

10. Finally, the script `./processTPFlow.sh` calculates the relative permeability using the 'processRelPermPF' utility.
```
cat relperm.csv
poro 0.427063 
perm 1.47315e-09 m2
Ca1 0.00103305 Ca2 0.0147272
Sw krw kwo 
0.958309 0.834284 0.063204 
0.920409 0.694674 0.154538 
0.882491 0.703487 0.219191 
0.843389 0.558375 0.347748 
0.805123 0.564986 0.399651 
0.768117 0.446355 0.513126 
0.733396 0.416055 0.629003 
0.697546 0.299419 0.614589 
0.661863 0.340407 0.638144 
0.62827 0.316294 0.715862 
```
![Micromodel relative permeability](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/micromodelRelPermPF.png)

Figure 7: Water-oil relative permeability in HM12_2_4 micromodel (Ca~1e-3).

Note that this relative permeability is strongly viscous dominated due to the large capillary number. Divide the flow rate by a factor 10 or 100 and increase the total time by the same to obtain a less viscous dominated relative permeability.