Welcome to the GeoChemFoam wiki!

First things first, let's get GeoChemFoam working on your system. These instructions will be for using GeoChemFoam Native version. For GeoChemFoam with Docker, please refer to the [GeoChemFoam with Docker: Set up](https://github.com/GeoChemFoam/GeoChemFoam/wiki/GeoChemFoam-with-Docker:-Set-up-and-run)

# Prerequisite:

## Current release (Not fully tested yet!)
GeoChemFoam-5.0 uses the ESI OpenCFD Release OpenFOAM-v2212. It is also compatible with the previous versions OpenFoam-V2206, OpenFoam-v2112 and OpenFoam-v2106. Compatibility with earlier versions hasn't been tested. Installation instruction can be obtained at:

https://www.openfoam.com

## Previous release

GeoChemFoam-4.8 uses the community extended OpenFoam foam-extend-4.0. It is recommended to use the standard OpenFoam-4.x for meshing of complex domain such as micro-CT images. The mesh can then be converted to foam-extend format using the compactFaceToFace utility. Installation instruction for these package can be obtained at:

https://openfoamwiki.net/index.php/Installation/Linux/foam-extend-4.0.

https://openfoamwiki.net/index.php/Installation/Linux/OpenFoam-4.x.

https://github.com/petebachant/compactFaceToFace

Paraview, available with any OpenFOAM distribution or through the package manager of
most popular Linux distributions, can be used for visualizing and also post processing the
results.

# Set-up file directory

Create a directory in your home folder named 'works':

`mkdir $HOME/works`

`cd $HOME/works`

# Clone GeoChemFoam:

`git clone https://github.com/GeoChemFoam/GeoChemFoam-4.8`

# Set-up the bashrc script:

The bashrc file gives the path to the foam-extend-4.0 directory, as well as a few aliases that are used during compilation. It is located in the 'etc' directory. To set-it up to your system, change line \#13, \#14 and \#15 according to your foam-extend-4.0 and OpenFoam-4.x installation directories. Then source the bashrc file.

`source etc/bashrc`

# Create an alias

`echo "alias gf48='source $HOME/works/GeoChemFoam-4.8/etc/bashrc'" >> $HOME/.bashrc`

This line means that whenever you start a new terminal window or tab, you should run the alias command associated to GeoChemFoam-4.8. In other words, whenever you start a new terminal, you should run:

`gf48`

# Compiling:

The following command compile the code:
	
`./Allwmake`
		
# Checks

To check that the code has correctly compiled, one can run the checkInstall command:

`./checkInstall.sh`

If the code has compiled correctly, the final line should be:

`Installation successful`