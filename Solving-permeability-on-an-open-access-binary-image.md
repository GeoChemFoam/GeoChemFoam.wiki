In this tutorial we are going to solve permeability using the flow solver in Tutorial 1 with water as the fluid using the on a segmented image downloaded from the digital rocks portal. 

1. Download [this image](https://www.digitalrocksportal.org/projects/317/origin_data/1360/) from the digital rocks portal. Note down the resolution. In this case the resolution is 2.25 microns as stated in the image information on the digital rocks portal. Also note down the dimensions of the image. In this case the dimensions are 1000 x 1000 x 1000 voxels as written on the digital rocks portal.

2. Open the image in [Fiji](https://fiji.sc). Do not skip this step! It is very important to confirm the image dimensions, resolution, and the value of the segmented phases. If you get these values wrong, GeoChemFoam will either crash or the results will be incorrect. In order to look at the image you will have to input the dimensions and the type of image. The type of image is 8-bit in this case and the dimensions are 1000x1000x1000. However, these values are not always recorded correctly and if you open the image and it looks odd, either the dimensions or the image type is probably wrong. You will need to figure out the correct ones before continuing. 

<img width="313" alt="Screenshot 2022-09-18 at 08 24 13" src="https://user-images.githubusercontent.com/42167513/190890743-7705931a-0047-465c-8560-7c986a38ad6e.png">

3. At first the image may appear blank. Go to Image->Adjust->Brightness&Contrast and set the maximum to 1 to view the image. 

4. Note down the value of the pores and the value of the grains. These can be found by mousing over each phase and looking at the value displayed in the dialog box. In this case the value of the pores is 0 and the value of the grains is 1. *Note: This must be a binary image - if there are more than 2 values in the image it cannot be used with this solver as is and you will have to segment it further. 

<img width="408" alt="Screenshot 2022-09-18 at 08 28 51" src="https://user-images.githubusercontent.com/42167513/190890874-2f2814c7-1844-4dc8-9ad5-f1fe50ec8d15.png">

5. Close the image and open the GeoChemFoam Docker. Copy the image into your $GCFOAM_RUNS directory. *Note: All images used in this tutorial must be 8-bit. If your image was not 8-bit, you can convert it using fiji by Image->Type->8-bit. Then repeat steps 2-4 on the 8-bit image. 

6. Compress the image into .tar.gz using the command `tar -czf Bentheimer_2d25um_binary.raw.tar.gz Bentheimer_2d25um_binary.raw`. Then copy the tarball into the $GCFOAM_IMG/raw/ directory. `cp Bentheimer_2d25um_binary.raw.tar.gz $GCFOAM_IMG/raw/`

7. Navigate to the tutorial 1 directory. `cd $GCFOAM_TUTORIALS/transport/multiSpeciesTransportFoam/Ketton` and open the createMesh.sh script `vi createMesh.sh`. Here there are several values that we need to change: the image name, dimensions, resolution, and value of the pores and grains. 

<img width="512" alt="Screenshot 2022-09-18 at 08 47 43" src="https://user-images.githubusercontent.com/42167513/190891520-845100fe-269e-4428-9809-144232310166.png">

8. Press `i` to go into insertion mode and edit these values to the ones you have noted down previously. Then press esc to leave insert mode and then `:wq` enter to save the changes and quit the editor. 

<img width="551" alt="Screenshot 2022-09-18 at 08 50 39" src="https://user-images.githubusercontent.com/42167513/190891779-92a693f4-234b-4e0b-9f30-17b04f7a3ff5.png">

9. Run `./createMesh.sh` the `./runSnappyHexMesh.sh` scripts to initialise the image mesh. If it ran the output should be: 
<img width="874" alt="Screenshot 2022-09-18 at 08 54 57" src="https://user-images.githubusercontent.com/42167513/190891831-7f0cbbfa-ee0d-4209-9e87-b9c05e2d4e3d.png">

10. Make a new directory for these simulations in your runs folder `mkdir $GCFOAM_RUNS/Bentheimer/` and then copy in your results  `cp -r ../Ketton/* $GCFOAM_RUNS/Bentheimer/` and [open them in Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Checking-your-mesh-with-Paraview). Do not skip this step! If the mesh is incorrect or incomplete, the flow will also be incorrect. 

<img width="1246" alt="Screenshot 2022-09-18 at 09 06 07" src="https://user-images.githubusercontent.com/42167513/190892250-4cb0d4ce-eb9a-47c7-a568-998ef61f9608.png">

11. Open the initCaseFlow.sh script `vi initCaseFlow.sh`. Here we need to change the viscosity value to that of water. Press `i` to go into insertion mode and edit the Visc value to 1e-6. Then press esc to leave insert mode and `:wq` enter to save the changes and quit the editor. 

12. Run `./initCaseFlow.sh` and `./runCaseFlow.sh` to compute the flow fields and permeability. 

<img width="869" alt="Screenshot 2022-09-18 at 09 17 07" src="https://user-images.githubusercontent.com/42167513/190892656-9ca1a64a-3678-4926-acf8-2da563da92bf.png">

13. Check that the flow solver has converged. `tail simpleFoamFlow.out`. In my case, it converged in 373 iterations. 

<img width="854" alt="Screenshot 2022-09-18 at 09 16 53" src="https://user-images.githubusercontent.com/42167513/190892649-12bf499e-d2ea-4810-80a8-fd9e4c4cdb53.png">

14. Run the `./processFlow.sh` script. Then look at the poroPerm.csv results file `cat poroPerm.csv`. Note that the reynolds number is great than 1. This means that the permeability results are invalid! To fix this we must decrease the pressure drop and rerun the flow. 

<img width="814" alt="Screenshot 2022-09-18 at 09 19 11" src="https://user-images.githubusercontent.com/42167513/190892727-79fe35d4-7eed-4fe6-95eb-ce742f6becbc.png">

15. First delete the flow results `./deleteFlow.sh`.

16. Edit initCaseFlow.sh and change the deltaP to a lower value. I have chose 0.1. 

17. Check that the flow solver has converged `tail simpleFoamFlow.out` and look at the poroPerm file `cat poroPerm.csv`. In this case the flow solver converged in 194 iterations and the Reynolds number is much less than 1. These permeability results are valid. 

<img width="807" alt="Screenshot 2022-09-18 at 09 40 50" src="https://user-images.githubusercontent.com/42167513/190893520-f1424810-7da7-4d8b-a2b3-31add561c9db.png">

18. Copy your results into your runs folder  `cp -r ../Ketton/* $GCFOAM_RUNS/Bentheimer/` and [plot the flow streamlines in Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Plotting-flow-streamlines-in-Paraview).

<img width="899" alt="Screenshot 2022-09-18 at 09 48 56" src="https://user-images.githubusercontent.com/42167513/190893822-3155e1ac-6c6e-4dcd-a471-859cbd07aaf1.png">





