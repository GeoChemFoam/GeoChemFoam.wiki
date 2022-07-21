Welcome to the GeoChemFoam wiki!

First things first, let's get GeoChemFoam working on your system. These instructions will be for using GeoChemFoam from docker. For a native GeoChemFoam install please refer to the [Install GeoChemFoam from source code page](https://github.com/GeoChemFoam/GeoChemFoam/wiki/GeoChemFoam-Native-version:-Install-GeoChemFoam-from-source-code)

# Set-up
1. Download the [docker desktop](https://hub.docker.com) version appropriate for your system. 

2. Open terminal or command prompt and pull the latest version of GeoChemFoam from the docker hub: 
`docker pull jcmaes/geochemfoam-4.8`

3. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: `docker run --mount type=bind,source="insert_your_folder",target="/home/gcfoam/works/GeoChemFoam-4.8/runs" -it jcmaes/geochemfoam-4.8:latest`, where you replace "insert_your_folder" by the name of the runs directory on your local machine.

That's it! GeoChemFoam is now ready to run simulations. 
