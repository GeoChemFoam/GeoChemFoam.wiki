In this example, we investigate species transport in a fracture-matrix system with 4 straight fractures. The geometry is a 5 cm x 5 cm solid grid with four fractures of aperture 2mm. The image is a 8-bit raw images where the fracture is represented by the label "1", which corresponds to eps=1.0, and the matrix voxels of value "2", which corresponds to eps=0.4. The domain is meshed using a 2D uniform grid with resolution of 200 microns. A constant pressure drop is applied between the left and right boundary and transport a species is simulated

1. Navigate to the correct tutorial: `cd $GCFOAM_TUTORIALS/basic/scalarTransportDBSFoam/4StraightFractures/` and copy it into 'runs' `cp -r ../4StraightFractures/ $GCFOAM_RUNS/.`. 

2. If you are using the Native version of GeoChemFoam, it is recommended that you run the test case from the runs directory `cd $GCFOAM_RUNS/4StraightFractures/`. If you are using Docker, it is recommended that you run the test case directly in its tutorial directory (for performance). `cd $GCFOAM_TUTORIALS/basic/scalarTransportDBSFoam/4StraightFractures/` . You will then need to copy the case and the result to the 'runs' directory after each step for visualisation.

3. Run the `./createMesh.sh` script to define the domain and mesh it. If you are using Docker, you need to copy the results in the runs folder to visualise them. `cp -r ../4StraightFractures/* $GCFOAM_RUNS/4StraightFractures/`

![FractureMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/FractureMesh.png)

Fig. 1 Mesh for species transport in a fracture matrix system with 4 straight fractures.

4.  Run the `./initCaseFlow.sh` script to initialise the flow solver with pressure drop, fluid properties and permeability of the matrix. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../4StraightFractures/* $GCFOAM_RUNS/4StraightFractures/`

5. Run the `./runCaseFlow.sh` to run the flow solver to create the velocity field. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../4StraightFractures/* $GCFOAM_RUNS/4StraightFractures/`

![FractureMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/FractureStream.png)
Fig. 2 Velocity fields.

6. Run the `./processFlow.sh` script to move the solution of simpleDBSFoam to the '0' folder (ready for the heat transfer simulation) and calculate flow properties. 
```
cat poroPerm.csv 
time poro perm Lpore Re UD tau
0 0.47296 2.87239e-09 0.000220422 0.00133221 2.85854e-06 1.10339

```

7. Run the `./initCaseTransport.sh` script to initialise the transport solver with diffusion coefficient and decompose if using multiple processors. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../4StraightFractures/* $GCFOAM_RUNS/4StraightFractures/`

8. Run the `./runCaseTransport.sh` script to run the transport solver. If you are using Docker, you need to copy the results to the runs folder to visualise them. `cp -r ../4StraightFractures/* $GCFOAM_RUNS/4StraightFractures/`

![FractureMesh](https://github.com/GeoChemFoam/GeoChemFoam/blob/main/wikiImages/4Frac.gif)
Fig. 3 Transport of species

9. Run the `./processTransport.sh` script to calculate concentration in fracture and matrix as well as the transfer coefficient

```
cat ST.csv 
time Tf Tm coeff
0 0 0 4.80045e-16
500 0.062039 0.0800135 -5.64452e-08
1000 0.122479 0.134181 -2.7467e-06
1500 0.182919 0.180711 2.33775e-05
2000 0.243297 0.226271 2.67769e-06
2500 0.301959 0.269625 1.04e-06
3000 0.355565 0.30562 7.46605e-07
3500 0.404131 0.33747 6.84365e-07
4000 0.448871 0.368734 6.29381e-07
4500 0.490132 0.400666 5.68778e-07
5000 0.527245 0.432394 5.12527e-07
5500 0.559564 0.46228 4.65598e-07
6000 0.587212 0.489434 4.28147e-07
6500 0.610835 0.513769 3.98631e-07
7000 0.631106 0.53546 3.75225e-07
7500 0.648537 0.554668 3.56297e-07
8000 0.663528 0.57156 3.40587e-07
8500 0.676452 0.586375 3.27231e-07
9000 0.68767 0.599414 3.15674e-07
9500 0.697511 0.610991 3.0556e-07
10000 0.706254 0.621384 2.96654e-07
10500 0.714125 0.63083 2.88759e-07
11000 0.721301 0.639516 2.81735e-07
11500 0.727916 0.647587 2.75464e-07
12000 0.734074 0.655153 2.69847e-07
12500 0.739855 0.6623 2.64798e-07
13000 0.745319 0.669096 2.60247e-07
13500 0.750517 0.675591 2.56131e-07
14000 0.755485 0.681828 2.52399e-07
14500 0.760254 0.687839 2.49007e-07
15000 0.764849 0.69365 2.45916e-07
15500 0.769288 0.699284 2.43095e-07
16000 0.773588 0.704757 2.40515e-07
16500 0.777763 0.710085 2.38154e-07
17000 0.781824 0.715278 2.35989e-07
17500 0.78578 0.720349 2.34005e-07
18000 0.789639 0.725305 2.32185e-07
18500 0.793408 0.730154 2.30518e-07
19000 0.797092 0.734903 2.28992e-07
19500 0.800698 0.739557 2.27596e-07
20000 0.80423 0.744122 2.26324e-07
20500 0.807691 0.748602 2.25167e-07
21000 0.811086 0.753001 2.24119e-07
21500 0.814417 0.757322 2.23176e-07
22000 0.817688 0.76157 2.22331e-07
22500 0.820901 0.765746 2.21582e-07
23000 0.824059 0.769855 2.20924e-07
23500 0.827163 0.773898 2.20354e-07
24000 0.830217 0.777878 2.1987e-07
24500 0.833221 0.781796 2.1947e-07
25000 0.836177 0.785656 2.1915e-07
25500 0.839088 0.789458 2.18909e-07
26000 0.841954 0.793205 2.18746e-07
26500 0.844777 0.796899 2.18659e-07
27000 0.847559 0.800539 2.18646e-07
27500 0.8503 0.804129 2.18707e-07
28000 0.853001 0.807669 2.1884e-07
28500 0.855664 0.811161 2.19044e-07
29000 0.85829 0.814605 2.19318e-07
29500 0.860878 0.818002 2.19661e-07
30000 0.863431 0.821354 2.20071e-07
30500 0.865948 0.824661 2.20549e-07
31000 0.86843 0.827923 2.21092e-07
31500 0.870878 0.831141 2.217e-07
32000 0.873293 0.834317 2.22372e-07
32500 0.875674 0.837449 2.23107e-07
33000 0.878022 0.84054 2.23903e-07
33500 0.880338 0.843588 2.24759e-07
34000 0.882621 0.846594 2.25675e-07
34500 0.884873 0.84956 2.2665e-07
35000 0.887092 0.852483 2.27681e-07
35500 0.88928 0.855366 2.28768e-07
36000 0.891436 0.858208 2.29909e-07
36500 0.893561 0.861009 2.31103e-07
37000 0.895655 0.863769 2.3235e-07
37500 0.897718 0.866488 2.33647e-07
38000 0.89975 0.869167 2.34993e-07
38500 0.901751 0.871806 2.36387e-07
39000 0.903721 0.874404 2.37828e-07
39500 0.90566 0.876962 2.39314e-07
40000 0.907569 0.87948 2.40843e-07
40500 0.909448 0.881957 2.42415e-07
41000 0.911296 0.884395 2.44027e-07
41500 0.913115 0.886793 2.4568e-07
42000 0.914903 0.889151 2.4737e-07
42500 0.916661 0.89147 2.49097e-07
43000 0.91839 0.893749 2.50859e-07
43500 0.920089 0.895989 2.52655e-07
44000 0.921759 0.898191 2.54484e-07
44500 0.923399 0.900353 2.56343e-07
45000 0.925011 0.902477 2.58232e-07
45500 0.926594 0.904563 2.6015e-07
46000 0.928148 0.906611 2.62094e-07
46500 0.929674 0.908621 2.64064e-07
47000 0.931172 0.910594 2.66058e-07
47500 0.932642 0.91253 2.68075e-07
48000 0.934085 0.91443 2.70113e-07
48500 0.9355 0.916293 2.72172e-07
49000 0.936889 0.91812 2.7425e-07
49500 0.938251 0.919912 2.76346e-07
50000 0.939586 0.921669 2.78457e-07
```
