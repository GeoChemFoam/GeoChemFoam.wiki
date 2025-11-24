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
0 0.430811 6.04172e-10 0.000105921 0.0150956 0.000160249 1.34331
5000 0.428129 4.74984e-10 9.421e-05 0.0135103 0.000160245 1.36245
10000 0.425403 3.84713e-10 8.50575e-05 0.0122759 0.000160244 1.38853
15000 0.422665 3.04599e-10 7.59296e-05 0.0110293 0.000160242 1.41462
20000 0.419909 2.37808e-10 6.73102e-05 0.00984145 0.000160241 1.44267
25000 0.417133 1.85501e-10 5.9646e-05 0.00877893 0.000160241 1.47409
30000 0.414347 1.44643e-10 5.2846e-05 0.00783031 0.00016024 1.5025
35000 0.411559 1.09351e-10 4.61043e-05 0.00687759 0.000160239 1.52601
40000 0.408764 7.74975e-11 3.89451e-05 0.00584933 0.000160238 1.54543
45000 0.405947 5.20524e-11 3.20281e-05 0.00484377 0.000160237 1.56144
50000 0.403099 3.37054e-11 2.58636e-05 0.00393902 0.000160233 1.57449

```