** Not updated for latest version GeoChemFoam-5.0 **

This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the ALE method. The geometry and fluid properties are described in [Maes et al 2022](https://www.frontiersin.org/articles/10.3389/feart.2022.917931/full).

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportALEFoam/3DcalcitePost $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/micromodel`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/multiphase/interFoam/micromodel`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and create a mesh by running the `./createMesh.sh` script. The image is a 536x300x40 voxel raw image with a resolution of 5 microns. First the image is unpacked and converted from a raw file to an stl using the 'raw2stl.py' script. A 134x75x10 background cartesian mesh is created (resolution is then 20 microns) and decomposed if using more than 1 processor. You can visualise the stl image ('constant/triSurface/Image_meshed.stl') using paraview and check that the outline of the blockMesh matches the image boundary (Fig. 1). If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../3DcalcitePost/* $GCFOAM_RUNS/3DcalcitePost/.`

![STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/calciteSTL.png)

Figure 1: STL image and mesh outline of 3DcalcitePost

4. Then the `./runSnappyHexMesh.sh` script is used to extract a mesh of the pore-space. The 'snappyHexMesh' utility is run, which snaps the background mesh to the stl image. First it removes all the cells that have more than 50% of their volume in the solid phase. Then, if nLevel defined in the createMesh script is equal to one, each cell that is in contact with the solid surface is refined once in each direction (resolution is then 10 microns). If nLevel is 2, each cells that are still in contact with the solid are refined once in each direction. And so on and so forth. Then the cells that have between 0-50% of volume in the solid are replaced by cells that latch the solid boundaries as much as possible. Then, the mesh is morpehd to satisfy threshold quality check. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../micromodel/* $GCFOAM_RUNS/3DcalcitePost/.`

![STL](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/calciteALEMesh.png)

Figure 2: Mesh for 3DcalcitePost

4. The script `./initCase.sh` prepares the case for reactive transport simulation. The flow rate, fluid properties and reaction constant are defined.

5. The script `./runCase0.sh` calculates the initial steady-state velocity and concentration in the domain.  One time-step (dt=1e-06) is performed and the velocity and concentration profile are solved with a steady-state solver. This is correct providing that the displacement of the solid surface is slow compared to the flow and transport in the system (see Maes et al., frontier in Earth Science, 2022). If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../3DcalcitePost/* $GCFOAM_RUNS/3DcalcitePost/.`

Fig. 2: Dissolution of a calcite post in acidic water using the DBS method - Initial concentration

6. The script `./runCase.sh` runs the simulation until t=800 s with the fluid and flow properties defined in the '/initCase.sh' script. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../3DcalcitePost/* $GCFOAM_RUNS/3DcalcitePost/.`

Fig. 3: Dissolution of a calcite post in acidic water using the DBS method - Concentration at t=800 s

7. The script `./runCase.sh` can be used to run the simulation until later time. Modify the 'TotalTime' in the script to 'TotalTime=1600' and run the simulation until t=1600 s.  If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../3DcalcitePost/* $GCFOAM_RUNS/3DcalcitePost/.`

Fig. 4: Dissolution of a calcite post in acidic water using the DBS method - Concentration at t=1600 s

8. The script `./processCase.sh` calculates the evolution of porosity and solid surface area using the 'processSolidArea' utility
```
cat solidArea.csv
time poro A
0 0.947227 3.31767e-07
800 0.952656 3.12307e-07
1600 0.957862 2.94512e-07
```

9. You can modify the script `./runCase.sh` to run it up to 12000 s. You can then use paraview to observe the dissolution of the post:

![3D calcite mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/calcitePost.gif)

Fig. 5: Dissolution of a calcite post in acidic water using the DBS method

5. The script `./init
6. The script 'runCase0.sh' initializes flow and concentration fields using a steady-state solver. `./runCase0.sh`

4. Copy the initial velocity field into your runs folder `cp -r ../3DcalcitePost/ $GCFOAM_RUNS/` [Plot your flow streamlines with Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Plotting-flow-streamlines-in-Paraview).

<img width="953" alt="Screenshot 2022-09-19 at 15 30 38" src="https://user-images.githubusercontent.com/42167513/191042129-d0602356-a27f-431c-980a-dbae32680080.png">

5. The script 'runCase.sh' run the simulation until t=1600 s and calculates the evolution of porosity. `./runCase.sh` which outputs the porosity and pore surface area.

<img width="193" alt="Screenshot 2022-09-19 at 16 56 00" src="https://user-images.githubusercontent.com/42167513/191079960-7b0015d7-3062-4e87-b5a3-ec99961bea4e.png">

6. Visualize the results in Paraview:

![3DCalcitePostALE](https://user-images.githubusercontent.com/42167513/191047551-53eb6bd3-a4e1-4057-a762-f778c719f27a.gif)

The evolution of the mineral shape and acid concentration. The mesh deforms as the calcite dissolves.
