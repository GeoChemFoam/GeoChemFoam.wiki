This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the ALE method. The geometry and fluid properties are described in Maes et al 2022.

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/reactiveTransport/reactiveTransportALEFoam/3DcalcitePost/`.

2. 

3. The script 'initCase.sh' creates the initial mesh from a stl image locate in 'constant/triSurface'. `./initCase.sh`

4. The script 'runCase0.sh' initializes flow and concentration fields using a steady-state solver. `./runCase0.sh`

5. The script 'runCase.sh' run the simulation until t=4000 s and calculate the evolution of porosity and permeability using the processPoroPerm utility. `./runCase.sh`

6. Visualize them in paraview: see Paraview tutorial 

The evolution of the mineral shape and acid concentration can be observed using paraview (see
paraview tutorial). We observe that the mesh deforms as the calcite dissolves.
