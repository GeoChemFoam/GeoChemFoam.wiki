So you've just set up GeoChemFoam with Docker? Great! Let's run a small test case to learn how to move and image into docker, run it with GeoChemFoam and then move the results back to your hard drive for analysis. This is very important as the docker will not automatically save the results! _If you close the docker without moving the results onto your hard drive they will be automatically deleted._ 

The first test case will be a multi-species transport in a Ketton Micro-CT image and corresponds to section 5.21 in the users manual. 

1. Start the GeoChemFoam docker in interactive mode with your data directory mounted to the data folder using the terminal application: 
'docker run --mount type=bind,source=/Users/hm/geochemfoam,target=/data -it jcmaes/geochemfoam-4.5'

2. Navigate to the correct tutorial folder: 'cd ~/home/gcfoam/works/GeoChemFoam-4.5/tutorials/transport/multiSpeciesTransportFoam/Ketton'.

3. Define the domain and mesh it by running the initCase.she script: './initCase.sh'

2. Run it with GeoChemFoam. 

4. Move the results back to your desktop

5. Exit the docker