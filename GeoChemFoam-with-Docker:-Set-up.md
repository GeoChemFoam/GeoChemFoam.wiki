Welcome to the GeoChemFoam wiki!

First things first, let's get GeoChemFoam working on your system. These instructions will be for using GeoChemFoam from docker. For a native GeoChemFoam install please refer to the [users manual](https://bitbucket.org/HWUCarbonates/geochemfoam-4.5/src/master/doc/). 

1. Download the [docker desktop](https://hub.docker.com) version appropriate for your system. 

2. Open terminal or command prompt and pull the latest version of GeoChemFoam from the docker hub: 
`docker pull jcmaes/geochemfoam`

3. Docker does not keep changes to data once it is closed. Therefore we need to specify an external repository for all of our input and output files: 
***

`docker volume create geochemfoam_data`
The location of the volume can be found using:
`docker volume inspect --format '{{ .Mountpoint }}' geochemfoam_data`

4. Using terminal launch the docker in interactive mode and mount the external data repository:
`docker run --mount source=geochemfoam_data,target=/data -it jcmaes/geochemfoam`

That's it! GeoChemFoam is now ready to run simulations. 
