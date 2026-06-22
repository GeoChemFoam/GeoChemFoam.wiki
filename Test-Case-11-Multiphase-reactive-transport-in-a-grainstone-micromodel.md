This test case simulate calcite surface complexation in a oil-filled 2D grainstone micromodel. The fluids are oil and water. The solid walls are oil-wet with a contact angle of 135 degrees. The pore space is initially filled with oil and we inject water from the left boundary at a constant flow rate. The surface of the solid has previously been equilibrated with a solution of 1000 mg of CaCl2 in water, and we are injecting a solution with lower concentration of CaCl2. Calcium ions are desorbed from the surface and replaced by hydrogen, which increases the pH near the pore walls.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransportFoam/2DGrainstonesMultiphaseReactiveTransport $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphaseReactiveTransport/interReactiveTransportFoam/2DGrainstonesMultiphaseReactiveTransport`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. The image is given in the stl format and it's total size is 1mmx0.6mmx0.1mm. A 0.4mmx0.25mmx0.01mm subdomain is selected and a cartesian mesh of size 200x125x1 is used to mesh it. If more than 1 processor is used (defined as NP), the mesh is decomposed. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check the outline of the blockMesh (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![Grainstones STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstonesMultiphaseSTL.png)
Figure 1: STL image and domain boundaries for 2D grainstone multiphase reactive transport.

4. Run the `./runSnappyHexMesh.sh` script. This script is used to extract a mesh of the pore-space. The 'snappyHexMesh' utility is run, which snaps the background mesh to the stl image. First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality check. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphaseMesh.png)
Figure 2: Mesh for a 2D grainstone micromodel for multiphase reactive transport.

5. Run the `./initCaseRT.sh` script. This script prepares the case for reactive transport simulation by defining the fluid properties and initial conditions. 

6. Run the script `./runCaseRT.sh` to solve the reactive transport problem from 0 to 1.5e-3 s. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneGif](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphase1.5e-3.png)

Figure 3: Concentration of H+ at t=1.5e-3 s during multiphase reactive transport in a 2D grainstone model.

7. Modify the Total time in 'runCaseRT.sh. to 3e-3 and rerun the script `./runCaseRT.sh` to solve the reactive transport problem from 1.5e-3 to 3e-3 s. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstonesMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstonesMultiphaseReactiveTransport/.`

![grainstoneGif](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphase3e-3.png)

Figure 4: Concentration of H+ at t=3e-3 s during multiphase reactive transport in a 2D grainstone micromodel.

8. Run the script `./processRT.sh` this script calculate the concentration of all components. Print the concentration of H+:
```
cat H+_phaseConc.csv
time T1 T2
0 0 0
0.0001 9.68896e-08 1.51974e-13
0.0002 9.02883e-08 3.62761e-13
0.0003 8.33267e-08 2.70982e-12
0.0004 7.70691e-08 4.54887e-12
0.0005 7.15777e-08 3.90606e-12
0.0006 6.76597e-08 4.3036e-12
0.0007 6.46676e-08 5.67192e-12
0.0008 6.25023e-08 5.87571e-12
0.0009 6.06337e-08 5.46816e-12
0.001 5.90766e-08 6.03304e-12
0.0011 5.77357e-08 6.36596e-12
0.0012 5.63139e-08 8.16797e-12
0.0013 5.49578e-08 6.72676e-12
0.0014 5.38535e-08 7.26907e-12
0.0015 5.2976e-08 7.70537e-12
0.0016 5.21952e-08 8.77912e-12
0.0017 5.14701e-08 8.78274e-12
0.0018 5.0838e-08 8.83056e-12
0.0019 5.02083e-08 8.0289e-12
0.002 4.97043e-08 8.3761e-12
0.0021 4.92624e-08 7.40002e-12
0.0022 4.88349e-08 6.95955e-12
0.0023 4.84277e-08 6.69068e-12
0.0024 4.81101e-08 5.70519e-12
0.0025 4.78895e-08 5.54149e-12
0.0026 4.76693e-08 5.60972e-12
0.0027 4.74692e-08 5.73871e-12
0.0028 4.72641e-08 5.85622e-12
0.0029 4.70536e-08 5.98108e-12
0.003 4.68357e-08 5.52239e-12
```