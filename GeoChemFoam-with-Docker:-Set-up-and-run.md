Welcome to the GeoChemFoam wiki!

First things first, let's get GeoChemFoam working on your system. These instructions will be for using GeoChemFoam from docker. For a native GeoChemFoam install please refer to the [Install GeoChemFoam from source code page](https://github.com/GeoChemFoam/GeoChemFoam/wiki/GeoChemFoam-with-native-version:-Install-GeoChemFoam-from-source-code)

# Set-up
1. Download the [docker desktop](https://hub.docker.com) version appropriate for your system. 

2. Open terminal or command prompt and pull the latest version of GeoChemFoam from the docker hub: 
`docker pull jcmaes/geochemfoam-4.7`

3. Docker does not keep changes to data once it is closed. Therefore we need to specify an external repository for all of our input and output files. For this we create a volume on docker `docker volume create geochemfoamdata`. The location of this volume on your system can be found using the `docker volume inspect geochemfoamdata` command.

4. Using terminal launch the docker in interactive mode and mount the external data repository to the folder 'data' in the base directory:
`docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.7`

5. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: `docker run --mount source=geochemfoamdata,target=/data -it jcmaes/geochemfoam-4.7`

That's it! GeoChemFoam is now ready to run simulations. 

# Run

1. Choose a tutorial from list in [HOME](https://github.com/GeoChemFoam/GeoChemFoam/wiki) and run it 

2. Save the results in your docker data volume `cp -r ../ ~/data/`

3. **Open another terminal** and run the command `docker ps` to find your container id. Then run `docker cp [CONTAINERID]:/home/gcfoam/data [PATH/TO/YOUR/GEOCHEMFOAM/DATA/FOLDER]`

