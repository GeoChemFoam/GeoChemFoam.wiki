This tutorial will use the results of running the initCase.sh and runCaseFlow.sh scripts in GeoChemFoam [Tutorial 01](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Test-Case-01----Species-transport). 

Step 1: Run the tutorial 1 initCase.sh and runCaseFlow.sh scripts and copy the results into a local directory by following steps 1-4 in Tutorial 1. 

Step 2: Load the results into Paraview by dragging the Paraview_loader.foam file from your results directory into Paraview. (If it is a big file you may need to wait a minute or two).

Step 3: Uncheck 'Skip Zero Time', then press 'Apply' and 'Refresh'. You should now how cell arrays U and p.

<img width="1161" alt="Screenshot 2022-09-17 at 08 19 48" src="https://user-images.githubusercontent.com/42167513/190845537-6bac7552-a849-44ea-b99b-f773875f5831.png">

Step 4: Select 'U' from the dropdown menu.

<img width="160" alt="Screenshot 2022-09-17 at 08 22 40" src="https://user-images.githubusercontent.com/42167513/190845616-1d0e48ef-ffb9-49b6-99f9-3c6fc2c002dc.png">

Step 5: Click on the stream tracer button:<img width="39" alt="Screenshot 2022-09-17 at 08 23 31" src="https://user-images.githubusercontent.com/42167513/190845621-90826751-bab3-4a1c-b947-fbdd4e1bd21c.png">. Then select 'point cloud' from the stream tracer properties.

<img width="400" alt="Screenshot 2022-09-17 at 08 25 45" src="https://user-images.githubusercontent.com/42167513/190845719-a807def1-c6dd-4a9e-8a0f-b653f3351403.png">

Step 6: Increase the radius of the sphere until it just barely encapsulates the mesh and then increase the number of point to at least 10,000, (but 50,000+ would be better), then press 'Apply'.  

<img width="1339" alt="Screenshot 2022-09-17 at 08 28 37" src="https://user-images.githubusercontent.com/42167513/190845814-924d9cd4-c540-4c97-8a5a-8320417d1d24.png">

Step 7: Paraview will now default to 'p', so reselect 'U' from the dropdown menu as in Step 4. Rescale the data to the visible range by clicking this: <img width="52" alt="Screenshot 2022-09-17 at 08 33 44" src="https://user-images.githubusercontent.com/42167513/190845969-001fa19d-4358-4c28-b140-bc3c73419be3.png">. You should now have something that looks like this:

<img width="912" alt="Screenshot 2022-09-17 at 08 32 41" src="https://user-images.githubusercontent.com/42167513/190845937-89c037d5-da9a-4409-9b82-2298a5e5d0e1.png">

Step 8 (optional): Uncheck 'show sphere'. Change the background color to black by searching for background in the properties pane and selecting black. 

<img width="457" alt="Screenshot 2022-09-17 at 08 36 47" src="https://user-images.githubusercontent.com/42167513/190846063-6d1c6293-4718-4aad-b887-d39c205a35e8.png">

Step 9 (optional): Change the color map to Jet with log scaling. First select the edit color map button if the colormap editor is not already displayed: <img width="37" alt="Screenshot 2022-09-17 at 08 37 45" src="https://user-images.githubusercontent.com/42167513/190846131-6e5d2792-aef9-460a-a35b-54a27c67b285.png">. Click the 'choose a preset button' in the colormap editor <img width="25" alt="Screenshot 2022-09-17 at 08 39 12" src="https://user-images.githubusercontent.com/42167513/190846163-b9fa434c-67b5-4582-8953-1a12ac5bd8da.png"> and then select 'Jet' and click Apply. Then check 'Use logscale when mapping data to colors'. You will get an error associated with having zero values in logspace. This is irrelevant and can be ignored. 

<img width="363" alt="Screenshot 2022-09-17 at 08 40 39" src="https://user-images.githubusercontent.com/42167513/190846200-d8b86586-5454-4442-bab2-065d5db94d56.png">

You can then click the rescale data to custom range button 
<img width="47" alt="Screenshot 2022-09-17 at 08 43 04" src="https://user-images.githubusercontent.com/42167513/190846290-01fcd6f8-7bbd-4e04-b587-71e2eb772ce7.png"> and rescale it to whatever range you wish. The appearance of the legend can be edited with this: 
<img width="24" alt="Screenshot 2022-09-17 at 08 44 22" src="https://user-images.githubusercontent.com/42167513/190846323-6c5f7e5b-0644-4dcf-a463-2a3c42e1d1de.png">

You should now have a figure that looks something like this: 

<img width="831" alt="Screenshot 2022-09-17 at 08 45 08" src="https://user-images.githubusercontent.com/42167513/190846337-d097025f-1175-4d25-89bb-955a6ce07042.png">

This figure can be exported using File-> Save Screenshot or File-> Save Animation if your simulation has multiple timesteps. 














