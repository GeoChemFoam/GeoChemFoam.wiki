In this tutorial we are going to solve permeability using the on a segmented image downloaded from the digital rocks portal. 

Step 1: Download [this image](https://www.digitalrocksportal.org/projects/317/origin_data/1360/) from the digital rocks portal. Note down the resolution. In this case the resolution is 2.25 microns as stated in the image information on the digital rocks portal. Also note down the dimensions of the image. In this case the dimensions are 1000 x 1000 x 1000 voxels as written on the digital rocks portal.

Step 2: Open the image in [Fiji](https://fiji.sc). Do not skip this step! It is very important to confirm the image dimensions, resolution, and the value of the segmented phases. If you get these values wrong, GeoChemFoam will either crash or the results will be incorrect. In order to look at the image you will have to input the dimensions and the type of image. The type of image is 8-bit in this case and the dimensions are 1000x1000x1000. However, these values are not always recorded correctly and if you open the image and it looks odd, either the dimensions or the image type is probably wrong. You will need to figure out the correct ones before continuing. 

<img width="313" alt="Screenshot 2022-09-18 at 08 24 13" src="https://user-images.githubusercontent.com/42167513/190890743-7705931a-0047-465c-8560-7c986a38ad6e.png">

Step 3: At first the image may appear blank. Go to Image->Adjust->Brightness&Contrast and set the maximum to 1 to view the image. 

Step 4: Note down the value of the pores and the value of the grains. These can be found by mousing over each phase and looking at the value displayed in the dialog box. In this case the value of the pores is 0 and the value of the grains is 1. *Note: This must be a binary image - if there are more than 2 values in the image it cannot be used with this solver as is and you will have to segment it further. 

<img width="408" alt="Screenshot 2022-09-18 at 08 28 51" src="https://user-images.githubusercontent.com/42167513/190890874-2f2814c7-1844-4dc8-9ad5-f1fe50ec8d15.png">

Step 5: Close the image and open the GeoChemFoam Docker. *Note: All images used in this tutorial must be 8-bit. If your image was not 8-bit, you can convert it using fiji by Image->Type->8-bit. Then repeat steps 2-4 on the 8-bit image. 

Step 6: 
