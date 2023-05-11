** Not updated for latest version GeoChemFoam-5.0 **

This test case simulate calcite surface complexation in a oil-filled 2D grainstone model. The fluid are oil and water. The solid walls are oil-wet with a contact angle of 135 degrees. The pore space is initially filled with oil and we inject water from the left boundary at a constant flow rate. The surface of the solid has previously been equilibrated with a solution of 1000 mg of CaCl2 in water, and we are injecting a solution with lower concentration of CaCl2. Calcium ions are desorbed from the surface and replaced by hydrogen, which increase the pH near the pore walls.

1. Navigate to the correct tutorial `cd $GCFOAM_TUTORIALS/reactiveTransport/multiphaseReactiveTransportFoam/2DGrainstoneMultiphaseReactiveTransport/` and copy it into 'runs' `cp -r ../2DGrainstoneMultiphaseReactiveTransport $GCFOAM_RUNS/`. 

2. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. The image is given in the stl format and it's total size is 1mmx0.6mmx0.1mm. A 0.4mmx0.25mmx0.01mm subdomain is selected and a cartesian mesh of size 200x125x1 is used to mesh it. If more than 1 processor is used, the mesh is decomposed. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check the outline of the blockMesh (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstoneMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstoneMultiphaseReactiveTransport/.`

![Grainstones STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstonesMultiphaseSTL.png)
Figure 1: STL image and domain boundaries for 2D grainstone multiphase reactive transport

3. Run the `./runSnappyHexMesh.sh` script. This script is used to extract a mesh of the pore-space. The 'snappyHexMesh' utility is run, which snaps the background mesh to the stl image. First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality check. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstoneMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstoneMultiphaseReactiveTransport/.`

![grainstoneMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphaseMesh.png)
Figure 2: Mesh for a 2D grainstone multiphase reactive transport

4. Run the `./initCaseRT.sh` script. This script prepares the case for reactive transport simulation by defining the fluid properties and initial condition. 

8. Run the script `./runCaseRT.sh` to solve the reactive transport problem from 0 to 4 s. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../2DGrainstoneMultiphaseReactiveTransport/* $GCFOAM_RUNS/2DGrainstoneMultiphaseReactiveTransport/.`

![grainstoneGif](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/grainstoneMultiphase.gif)

Figure 3: Evolution of concentration of H+ during multiphase reactive transport in a 2D grainstone model.

9. Run the script `./processRT.sh` this script calculate the concentration of all component. Print the concentration of H+:
```
cat H+_phaseConc.csv
```