This test case simulates the dissolution of a calcite post by injection of acidic water in a microchannel using the Darcy-Brinkman-Stokes method. The case is presented with and without adaptive mesh refinement (AMR). The geometry and fluid properties are described in Maes et al, frontier in Earth Science, 2022.

1. Choose the correct tutorial and copy it into 'runs' `cp -r ~/works/GeoChemFoam-4.7/tutorials/reactiveTransport/reactiveTransportDBSFoam/3DcalcitePost ~/works/GeoChemFoam-4.7/runs/`

2. Navigate to 'runs/3DcalcitePost'. `cd ~/works/GeoChemFoam-4.7/runs/3DcalcitePost`

3. The script './initCase.sh' set and mesh the domain  using an adaptive mesh based on the solid surface. A (134 75 10) grid is created, the epsilon field is extracted from the h5 file, with values average in each grid blocks. Then, every cell for which epsilon has a value between 0.01 and 1 is refined. `./initCase.sh`

4. The scripts 'runCase0.sh' calculates the initial steady-state velocity and concentration in the domain. `./runCase0.sh`

5. The scripts 'runCase.sh' runs the simulation until t=4000 s and calculate the evolution of porosity and permeability using the processPoroPerm utility `./runCase.sh`

6. The evolution of the mineral shape and acid concentration can be observed using paraview (see paraview tutorial). We observe that the mesh deforms as the calcite dissolves (Fig 1).

![Calcite Dissolution](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/CalcitePostDissolution.png)

Fig. 1: Numerical simulation of the dissolution of a calcite post in acidic water using the DBS method