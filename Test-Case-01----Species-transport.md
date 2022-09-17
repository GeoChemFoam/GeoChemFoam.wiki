So you've just set up GeoChemFoam? Great! Let's run a test case. The first test case will be a multi-species transport in a Ketton Micro-CT image. This test case will first mesh a microCT image, then calculate the flow fields and permeability, and finally simulate the transport of a species in a Ketton micro-CT image. The image we will be working with is a 3D micro-CT image of Ketton Limestone. It can be found in the '$GCFOAM_IMG/raw directory with the name Ketton.raw.tar.gz. 

1. Copy the tutorial into the runs directory. `cp -r $GCFOAM_TUTORIALS/transport/multiSpeciesTransportFoam/Ketton $GCFOAM_RUNS/.`

2. If you are using the **Native version** of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/Ketton`. If you are using **Docker**, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/transport/multiSpeciesTransportFoam/Ketton`. You will then need to copy the case in the result in the runs directory after each step for visualisation.

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script in the Ketton folder: `./initCase.sh`. This is a shell script that runs various openfoam and python modules to create a mesh from the input image and splits it among 8 processors. The image is a A 512<sup>3</sup> voxel raw micro-CT image with resolution of 5.3 microns. A 300<sup>3</sup> box is meshed using a 75x75x75 mesh (resolution 21.2 microns). First the number of processors is defined. Then the image is unpacked and converted from a raw file to an stl using the 'raw2stl.py' script. The background mesh is created using 'blockMesh'. That mesh is then decomposed among the processors using 'decomposePar'. 'SnappyHexMesh' is then run, which snaps the stl to the background mesh, using refinementSurface, so that each of the cells crossed by a solid face is refined twice in each direction (making the resolution of the mesh 10.6 microns). First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality checks. 'reconstructParMesh' is then run to decompose the new mesh cleanly, and finally the mesh is scaled to the image resolution using 'transformPoints'. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Ketton/* $GCFOAM_RUNS/Ketton/.` Do not move on from this step until you have [checked your mesh in Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Checking-your-mesh-with-Paraview)!!!!

![Ketton Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Ketton_Mesh.png)

Figure 1: The meshed pore space of a Ketton micro-CT image. 

4. Calculate the flow field in the X direction from left to right using the runCaseFlow.sh script: `./runCaseFlow.sh`. This shell script decomposes the mesh for flow using decomposePar. Simple foam is then run to compute the flow in the pore space from a pressure drop of 10 Pa defined in the runCaseFlow.sh script. Then, the solution is reconstructed using 'reconstructPar'. Permeability is then calculated using 'processPoroPerm'. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Ketton/* $GCFOAM_RUNS/Ketton/.` Do not move on from this step until you have [plotted your flow streamlines in Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Plotting-flow-streamlines-in-Paraview)!!!

![Velocity Streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/KettonStreamlines.png)

Figure 2: The velocity streamlines inside the pore space of Ketton.
```
cat poroPerm.csv
time poro perm Lpore Re UD
0 0.131522 5.19781e-12 1.7781e-05 0.0197082 0.00218667
```

5. Calculate the transport using the runCaseTransport.sh script: `./runCaseTransport.sh`. This shell script first copies the relevant files defining the concentration of species at the boundaries and then decomposes the mesh for transport using 'decomposePar'. Then multispecies transport is run using 'multiSpeciesTransportFoam'. The mesh is then reconstructed using 'reconstructPar' and the concentrations are processed using 'processConcentration'. The transport of species can be visualized using paraview. If you are using **Docker**, you need to copy the results in the runs folder to visualise them. `cp -r ../Ketton/* $GCFOAM_RUNS/Ketton/.`

![Ketton Trasport](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/KettonSpecies.gif)

Figure 3: Evolution of species concentration map in a Ketton micro-CT image

```
cat Species_con.csv
time C
0 0
0.01 0.316186
0.02 0.461107
0.03 0.57284
0.04 0.662512
0.05 0.734088
0.06 0.790738
0.07 0.83534
0.08 0.870353
0.09 0.897811
0.1 0.919347
```

![Ketton Species](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Species.png)

Figure 5: Evolution of species concentration in a Ketton micro-CT image