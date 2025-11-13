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
0 0.430811 6.68259e-10 0.000111397 0.0158764 0.000160252 1.34061
5000 0.428122 5.07457e-10 9.73779e-05 0.0139649 0.000160246 1.35969
10000 0.425384 4.08922e-10 8.7695e-05 0.0126572 0.000160245 1.3863
15000 0.422637 3.21514e-10 7.80119e-05 0.0113326 0.000160242 1.41259
20000 0.419874 2.49217e-10 6.89087e-05 0.010076 0.000160241 1.44111
25000 0.41709 1.93421e-10 6.0909e-05 0.00896574 0.000160242 1.47311
30000 0.4143 1.50621e-10 5.393e-05 0.00799186 0.00016024 1.50177
35000 0.411509 1.13806e-10 4.70368e-05 0.00701756 0.000160239 1.52544
40000 0.408711 8.04359e-11 3.96791e-05 0.00596035 0.000160238 1.54518
45000 0.405892 5.39719e-11 3.26155e-05 0.00493327 0.000160237 1.56166
50000 0.403043 3.50511e-11 2.63767e-05 0.00401775 0.000160234 1.57528
```