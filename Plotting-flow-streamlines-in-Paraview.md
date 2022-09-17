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







