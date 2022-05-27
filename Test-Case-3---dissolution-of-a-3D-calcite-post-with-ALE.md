This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the ALE method. The geometry and fluid properties are described in Maes et al 2022.

1. Navigate to the correct tutorial folder: `cd ~/works/GeoChemFoam-4.6/tutorials/reactiveTransport/dissolTransportDyMFoam/3DcalcitePost`.

2. The script 'runCase.sh' run the simulation until t=1800 s and calculate the evolution of
porosity and permeability using the processPoroPerm utility. `./runCaseAMR.sh`

The evolution of the mineral shape and acid concentration can be observed using paraview (see
paraview tutorial). We observe that the mesh deforms as the calcite dissolves.

3. Visualise them in paraview: see Paraview tutorial 