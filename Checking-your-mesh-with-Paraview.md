This tutorial will use the results of running the initCase.sh script in GeoChemFoam [Tutorial 01](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Test-Case-01----Species-transport). 

1. Download, install, and open [Paraview](https://www.paraview.org). 

2. Run the tutorial 1 createMesh.sh script and copy the results into a local directory by following steps 1-3 in Tutorial 1. 

3. Load the results into Paraview by dragging the Paraview_loader.foam file from your results directory into Paraview.

<img width="400" alt="Screenshot 2022-09-17 at 07 41 24" src="https://user-images.githubusercontent.com/42167513/190844237-42632f72-c26e-4e8d-b740-d7a3a3f1ea6d.png">
<img width="400" alt="Screenshot 2022-09-17 at 07 42 09" src="https://user-images.githubusercontent.com/42167513/190844245-5878f75a-73cb-4b36-ab67-e114c46d4a0c.png">

4. Uncheck 'Skip Zero Time', then press 'Apply' and 'Refresh'.

<img width="400" alt="Screenshot 2022-09-17 at 07 45 05" src="https://user-images.githubusercontent.com/42167513/190844334-ac72f310-cd26-4bf1-8b6b-208824a2001b.png">

5. Select 'decomposed case' if your case has not been reconstructed (in the tutorials the cases have not been reconstructed).

<img width="339" alt="Screenshot 2023-05-12 at 16 31 03" src="https://github.com/GeoChemFoam/GeoChemFoam/assets/42167513/9a49da09-c7e4-4df4-8b58-c259ee19fcb0">

6. Select 'Surface with Edges' from the drop down menu.

<img width="400" alt="Screenshot 2022-09-17 at 07 58 53" src="https://user-images.githubusercontent.com/42167513/190844892-1f0ff249-93b9-41e1-af2a-a87f4359feb2.png">

7. Search for and uncheck 'Decompose Polyhedra' and press 'Apply'.

<img width="400" alt="Screenshot 2022-09-17 at 07 48 02" src="https://user-images.githubusercontent.com/42167513/190844450-c7091b64-fe72-4c2b-abea-d6c7cbea2b2a.png">

You should now see something like this:

<img width="500" alt="Screenshot 2022-09-17 at 07 59 21" src="https://user-images.githubusercontent.com/42167513/190844918-16ffc7e4-a23a-4b9b-9c6a-b1dd1ee9d68c.png">

8. Check that it looks like what you would expect, that it has an inlet and outlet.

<img width="400" alt="Screenshot 2022-09-17 at 08 04 24" src="https://user-images.githubusercontent.com/42167513/190845021-9e120f81-792c-4a60-b203-6cc64c10bc05.png">

9. Check that it hasn't cut off bits of the pore-space that were too small to mesh. You can zoom in to examine the individual mesh components:

<img width="500" alt="Screenshot 2022-09-17 at 08 00 38" src="https://user-images.githubusercontent.com/42167513/190844982-53e0fc46-9ebb-4f05-9767-b01a14367e1b.png">









