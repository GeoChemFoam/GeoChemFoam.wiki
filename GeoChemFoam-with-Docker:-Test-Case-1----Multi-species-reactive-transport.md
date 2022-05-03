So you've just set up GeoChemFoam with Docker? Great! Let's run a test case. The first test case will be a multi-species transport in a Ketton Micro-CT image and corresponds to section 5.1 in the users manual. This test case will first mesh a microCT image, then calculate the flow fields and permeability, and finally simulate the transport of components in a Ketton micro-CT image. Two components are considered, Na+, with a diffusion coefficient D = 10<sup>-8</sup> m<sup>2</sup>/s, and Cl-, with a diffusion coefficient D = 10<sup>-11</sup> m<sup>2</sup>. The aim is to compare a diffusion dominated transport and an advection dominated transport.

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.5`

2. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.5/tutorials/transport/multiSpeciesTransportFoam/Ketton ~/works/GeoChemFoam-4.6/runs/`. The image we will be working with is a 3D micro-CT image of Ketton Limestone. It can be found in the 'Ketton/constant/triSurface' directory with the name Ketton.raw.tar.gz. 

3. We first need to define the domain, unpack the image and mesh it by running the initCase.sh script in the Ketton folder: `./initCase.sh`. Note: This is a shell script that runs various openfoam and python modules to create a mesh from the input image and splits it among 8 processors. First the number of processors is defined. Then the image is unpacked and converted from a raw file to an stl using the 'raw2stl.py' script. A background mesh is created using 'blockMesh' which is a cubic cartesian mesh of the size equal to the image with the number of cells defined in system/blockMeshDict. That mesh is then decomposed among the processors using 'decomposePar'. 'SnappyHexMesh' is then run, which snaps the stl to the background mesh. First it removes all the cells that have more than 50% of their volume in the solid phase, then replaces the cells that have between 0-50% of volume in the solid by cells that latch the solid boundaries as much as possible, then it morphs the mesh to satisfy threshold quality checks. 'reconstructParMesh' is then run to decompose the new mesh cleanly. The mesh is then renumbered for each processor using 'renumberMesh', a final check is run using 'checkMesh', and finally the mesh is scaled to the image resolution using 'transformPoints'. 


A 512<sup>3</sup> voxel raw micro-CT image with resolution of 5.3 microns is included in 'constant/triSurface'. The 'raw2stl.py' python script in the same folder create the corresponding stl image. A 300<sup>3</sup> box is meshed using a 75x75x75 mesh. The pore-space is then meshed using the OpenFOAM snappyHexMesh utility using refinementSurface, so that each of the cells crossed by a solid face is refined twice in each direction (making the resolution of the mesh 10.6 microns).

![Ketton Mesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Ketton_Mesh.png)

Figure 1: The meshed pore space of a Ketton micro-CT image. 

4. Calculate the flow field in the X direction from left to right using the runCaseFlow.sh script: `./runCaseFlow.sh`. This shell script decomposes the mesh for flow using decomposePar. Simple foam is then run to compute the flow in the pore space and then the mesh is reconstructed using 'reconstructPar'. Permeability is then calculated using 'processPoroPerm'. Note: To change the direction of flow to the Z direction the 'p' and 'U' files in the 0_orig folder must be edited by switching the left and right boundaries to top and bottom and the 'system/postProcessDict' file to direction 2 so that the permeability is calculated in the Z direction. The lines that must be changed are shown underlined in white [here](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/SwapXandZ.png).

![Velocity Streamlines](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Ketton_VelocityStreamlines_300s.png)

Figure 2: The velocity streamlines inside the pore space of Ketton at time = 300s. 

The script 'runCaseFlow.sh' calculates the flow field using the OpenFOAM simpleFoam solver, and then calculates the porosity and permeability using the processPoroPerm utility. The results are written in a 'poroPerm.csv' file.
 
5. Calculate the transport using the runCaseTransport.sh script: `./runCaseTransport.sh`. This shell script first copies the relevant files defining the concentration of Na- and Cl+ at the boundaries and then decomposes the mesh for transport using 'decomposePar'. Then multispecies transport is run using 'multiSpeciesTransportFoam'. The mesh is then reconstructed using 'reconstructPar' and the concentrations are processed using 'processConcentration'.

![Ketton Trasport](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/UsersGuidefigures/KettonC.jpg)

Figure 3: Evolution of average concentration of two components in a Ketton micro-CT image

![Cl- Concentration at 300s](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Ketton_Cl-_300s.png)

Figure 4: The concentration of Cl- at 300s.

![Na+ concentration at 300s.](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/Ketton_Na_300s.png)

Figure 5: The concentration of Na+ at 300s.

6. Save the results in your docker data volume `cp -r ../ ~/data/`

7. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

8. Visualise them in paraview: see Paraview tutorial 