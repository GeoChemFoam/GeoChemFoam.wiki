This test case simulate calcite surface complexation in a oil-filled 2D porous domain and corresponds to section 5.9 of the users manual. The geometry is defined in 'constant/triSurface' and meshed using the OpenFOAM snappyHexMesh utility. The domain is a 0.92 mm by 0.28 mm porous media of porosity 0.57. The fluid are oil and water. The solid walls are oil-wet with a contact angle of 135 degrees. The pore space is initially filled with oil and we inject water from the left boundary at a constant velocity u = 0:01 m/s. The surface of the solid has previously been equilibrated with a solution of 1000 mg of CaCl2 in water, and we are injecting a solution with lower concentration of 100 mg of CaCl2. Calcium ions are desorbed from the surface and replaced by hydrogen, which increase the pH near the pore walls. The script runCase.sh runs the case for 10 ms with a report interval of 0.5 ms. 

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.6`

2. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/multiphaseReactiveTransport/interReactiveTransportFoam/poreSpaceReactiveTransport`.

3. Run the case with `./runCase.sh`

The figure below shows the evolution of the concentration of H+ using paraview. As the water front
progresses in the domain, more and more Ca+2 are desorbed from pore walls and replaced by
H+. The pH increases accordingly.

Figure: Numerical simulation of multiphase reactive transport in porous media with surface
complexation.

4. Save the results in your docker data volume `cp -r ../ ~/data/`

5. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

6. Visualise them in paraview: see Paraview tutorial 
