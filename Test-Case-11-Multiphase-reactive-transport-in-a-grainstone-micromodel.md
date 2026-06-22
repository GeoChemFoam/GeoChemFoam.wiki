This test case simulate calcite surface complexation in a oil-filled 2D grainstone micromodel. The fluids are oil and water. The solid walls are oil-wet with a contact angle of 135 degrees. The pore space is initially filled with oil and we inject water from the left boundary at a constant flow rate. The surface of the solid has previously been equilibrated with a solution of 1000 mg of CaCl2 in water, and we are injecting a solution with lower concentration of CaCl2. Calcium ions are desorbed from the surface and replaced by hydrogen, which increases the pH near the pore walls.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransportFoam/2DGrainstonesMultiphaseReactiveTransport/$GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransportFoam/2DGrainstonesMultiphaseReactiveTransport`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

2. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. The image is given in the stl format and it's total size is 1mmx0.6mmx0.1mm. A 0.4mmx0.25mmx0.01mm subdomain is selected and a cartesian mesh of size 200x125x1 is used to mesh it. If more than 1 processor is used (defined as NP), the mesh is decomposed. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check the outline of the blockMesh (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![Grainstones STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstonesMultiphaseSTL.png)
Figure 1: STL image and domain boundaries for 2D grainstone multiphase reactive transport.

3. Run the `./runSnappyHexMesh.sh` script. This script is used to extract a mesh of the pore-space. The 'snappyHexMesh' utility is run, which snaps the background mesh to the stl image. First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality check. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphaseMesh.png)
Figure 2: Mesh for a 2D grainstone micromodel for multiphase reactive transport.

4. Run the `./initCaseRT.sh` script. This script prepares the case for reactive transport simulation by defining the fluid properties and initial conditions. 

8. Run the script `./runCaseRT.sh` to solve the reactive transport problem from 0 to 1.5e-3 s. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneGif](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphase1.5e-3.png)

Figure 3: Concentration of H+ at t=1.5e-3 s during multiphase reactive transport in a 2D grainstone model.

9. Modify the Total time in 'runCaseRT.sh. to 3e-3 and rerun the script `./runCaseRT.sh` to solve the reactive transport problem from 1.5e-3 to 3e-3 s. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneGif](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphase3e-3.png)

Figure 4: Concentration of H+ at t=3e-3 s during multiphase reactive transport in a 2D grainstone micromodel.

10. Run the script `./processRT.sh` this script calculate the concentration of all components. Print the concentration of H+:
```
cat H+_phaseConc.csv
time T1 T2
0 0 0
0.0001 9.68897e-08 1.51974e-13
0.0002 9.02885e-08 3.62752e-13
0.0003 8.33269e-08 2.70951e-12
0.0004 7.70681e-08 4.54834e-12
0.0005 7.15757e-08 3.90576e-12
0.0006 6.76569e-08 4.30346e-12
0.0007 6.46651e-08 5.67201e-12
0.0008 6.24992e-08 5.87601e-12
0.0009 6.06311e-08 5.46869e-12
0.001 5.9073e-08 6.03382e-12
0.0011 5.77313e-08 6.36662e-12
0.0012 5.6308e-08 8.16897e-12
0.0013 5.49514e-08 6.72783e-12
0.0014 5.38467e-08 7.27044e-12
0.0015 5.29688e-08 7.7076e-12
0.0016 5.52272e-08 8.77786e-12
0.0017 5.76651e-08 8.7646e-12
0.0018 5.99481e-08 8.74345e-12
0.0019 6.20122e-08 7.94821e-12
0.002 6.38903e-08 8.18337e-12
0.0021 6.55989e-08 7.25049e-12
0.0022 6.71462e-08 7.27735e-12
0.0023 6.856e-08 7.28302e-12
0.0024 6.98726e-08 5.95073e-12
0.0025 7.10643e-08 5.75336e-12
0.0026 7.21573e-08 5.8489e-12
0.0027 7.31696e-08 6.01197e-12
0.0028 7.41185e-08 6.16069e-12
0.0029 7.50147e-08 6.2996e-12
0.003 7.58582e-08 5.78653e-12

```