** Not updated for latest version GeoChemFoam-5.0 **

This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the ALE method. The geometry and fluid properties are described in [Maes et al 2022](https://www.frontiersin.org/articles/10.3389/feart.2022.917931/full).

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportALEFoam/3DcalcitePost/`.

2. The script 'initCase.sh' creates the initial mesh from a stl image located in 'constant/triSurface'. Future versions will be updated with the full image initialisation protocol from .raw. Initialise the image with `./initCase.sh`. 

3. Copy the initial mesh into your runs folder `cp -r ../3DcalcitePost/ $GCFOAM_RUNS/` [Check your mesh with Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Checking-your-mesh-with-Paraview). 

<img width="799" alt="Screenshot 2022-09-19 at 15 26 00" src="https://user-images.githubusercontent.com/42167513/191041164-df1f343d-e1fa-44ff-bc72-4f689918d91f.png">

3. The script 'runCase0.sh' initializes flow and concentration fields using a steady-state solver. `./runCase0.sh`

4. Copy the initial velocity field into your runs folder `cp -r ../3DcalcitePost/ $GCFOAM_RUNS/` [Plot your flow streamlines with Paraview](https://github.com/GeoChemFoam/GeoChemFoam/wiki/Plotting-flow-streamlines-in-Paraview).

<img width="953" alt="Screenshot 2022-09-19 at 15 30 38" src="https://user-images.githubusercontent.com/42167513/191042129-d0602356-a27f-431c-980a-dbae32680080.png">

5. The script 'runCase.sh' run the simulation until t=1600 s and calculates the evolution of porosity. `./runCase.sh` which outputs the porosity and pore surface area.

<img width="193" alt="Screenshot 2022-09-19 at 16 56 00" src="https://user-images.githubusercontent.com/42167513/191079960-7b0015d7-3062-4e87-b5a3-ec99961bea4e.png">

6. Visualize the results in Paraview:

![3DCalcitePostALE](https://user-images.githubusercontent.com/42167513/191047551-53eb6bd3-a4e1-4057-a762-f778c719f27a.gif)

The evolution of the mineral shape and acid concentration. The mesh deforms as the calcite dissolves.
