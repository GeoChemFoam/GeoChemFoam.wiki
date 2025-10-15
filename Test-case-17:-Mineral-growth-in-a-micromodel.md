This test case simulates the deposition of a mineral by injection of a super-saturated solution using the Darcy-Brinkman-Stokes method. The domain is of size 2 mm by 4 mm with injection and production zone on each side.

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportDBSFoam/mineralGrowth $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/mineralGrowth`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportDBSFoam/mineralgrowth`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and mesh it by running the `./createMesh.sh` script. This is a shell script that runs various openfoam and python modules to create a mesh from the input image. The image is a A 2000x2000x10 voxel raw image. We use a resolution of 20 microns. A 200x400x4 box is meshed using a 100x200 2D mesh, (making the resolution 40 microns).  The image is read and the field eps for local porosity is created by binning the higher resolution values. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../mineralGrowth/* $GCFOAM_RUNS/mineralgrowth/.`

![mineralGrowth mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/MineralgrowthMesh.png)

Fig. 1: Mineral deposition in micromodel using the DBS method - Mesh

4. The script `./initCase.sh` prepares the case for reactive transport simulation. The flow rate, fluid properties and reaction constant are defined. The Kozeny-Carman constant to calculate the permeability of each voxel as a function of porosity is also defined.

5. The script `./runCase0.sh` calculates the initial steady-state velocity and concentration in the domain.  One time-step (dt=1e-06) is performed and the velocity and concentration profile are solved with a steady-state solver. This is correct providing that the displacement of the solid surface is slow compared to the flow and transport in the system (see Maes et al., Frontiers in Earth Science, 2022). If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../mineralGrowth/* $GCFOAM_RUNS/mineralgrowth/.`

![mineralGrowth 0](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/mineralGrowth0.png)

Fig. 2: Mineral deposition in a micromodel using the DBS method - Initial concentration

6. The script `./runCase.sh` runs the simulation until t=50000s with the fluid and flow properties defined in the '/initCase.sh' script. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../mineralGrowth/* $GCFOAM_RUNS/mineralGrowth/.`

![mineralgrwoth 1](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/mineralGrowth1.png)

Fig. 3: Mineral deposition in a micromodel using the DBS method - Concentration at t=50000 s

7. The script `./processPoroPerm.sh` calculates the evolution of porosity and solid surface area using the 'processPoroPerm' utility
```
time poro perm Lpore Re UD tau
0 0.428482 6.51362e-10 0.000110278 0.0154073 0.000156246 1.3481
5000 0.425867 4.95007e-10 9.64303e-05 0.0135547 0.000156239 1.36777
10000 0.4232 4.01033e-10 8.70688e-05 0.0123158 0.000156238 1.39404
15000 0.420526 3.16051e-10 7.75403e-05 0.0110376 0.000156236 1.41986
20000 0.417837 2.4529e-10 6.85301e-05 0.00981779 0.000156235 1.44819
25000 0.415126 1.90624e-10 6.06099e-05 0.00873982 0.000156235 1.48017
30000 0.412408 1.48609e-10 5.36913e-05 0.00779315 0.000156234 1.50867
35000 0.409691 1.12474e-10 4.68643e-05 0.00684729 0.000156233 1.5324
40000 0.406966 7.98331e-11 3.96148e-05 0.00582678 0.000156232 1.55268
45000 0.404223 5.37193e-11 3.26062e-05 0.00482841 0.00015623 1.56974
50000 0.40145 3.48194e-11 2.63415e-05 0.0039276 0.000156228 1.58335
```