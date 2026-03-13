Welcome to the GeoChemFoam wiki!

First things first, let's get GeoChemFoam working on your system. These instructions will be for using GeoChemFoam Native version. For GeoChemFoam with Docker, please refer to the [GeoChemFoam with Docker: Set up](https://github.com/GeoChemFoam/GeoChemFoam/wiki/GeoChemFoam-with-Docker:-Set-up-and-run)

# Prerequisite:

For full compilation of OpenFOAM and GeoChemFoam, the following packages should be installed:

`sudo apt-get install -y git-core build-essential binutils-dev cmake flex bear bison zlib1g-dev libncurses5-dev libreadline-dev libxt-dev rpm mercurial graphviz libncurses-dev libxt-dev libboost-system-dev libboost-thread-dev libgmp-dev libmpfr-dev libcgal-dev python3 python3-dev python3-tk python3-pip python3-venv python-is-python3 bc curl wget openmpi-bin libopenmpi-dev default-jdk`

# Python for tutorial scripts:

If you are planning on running the tutorials, python is required. We recommend downloading and installing the latest version of anaconda (https://www.anaconda.com) for your system. To install Anaconda3-2025.12-2, you can use:

`wget https://repo.anaconda.com/archive/Anaconda3-2025.12-2-Linux-x86_64.sh -O anaconda.sh`

`bash anaconda.sh`

Then, to create your python conda environment:

`conda create --name gcfoam python=3.12`

To initialise and ativate your gcfoam conda environmnent from a fresh terminal

`conda init`

`conda activate gcfoam`

GeoChemFoam requires a list of python packages that are described in a requirements.txt file, which can be downloaded from https://github.com/GeoChemFoam/GeoChemFoam. To install all required packages:

`pip install -r requirements.txt`

# OpenFOAM

GeoChemFoam-5.2 uses the ESI OpenCFD Release OpenFOAM-v2212. It is also compatible with the previous versions OpenFoam-V2206, OpenFoam-v2112 and OpenFoam-v2106. Compatibility with other versions hasn't been tested. Installation instruction can be obtained at:

https://www.openfoam.com

To install OpenFOAM through the debian package, add the repository:

`curl -s https://dl.openfoam.com/add-debian-repo.sh | sudo bash`

Then update the repository information

`sudo apt-get update`

And finally installed OpenFOAM:

`sudo apt-get install openfoam2212-default`

# Set-up file directory

Create a directory in your home folder named 'works':

`mkdir $HOME/works`

`cd $HOME/works`

# Clone GeoChemFoam:

`git clone https://github.com/GeoChemFoam/GeoChemFoam-5.2`

# Set-up the bashrc script:

The bashrc file gives the path to the openfoam directory, as well as a few aliases that are used during compilation. It is located in the 'etc' directory. To set-it up to your system, change line \#13 and \#14 according to your openfoam installation directories (nothing to do if in /usr/lib/openfoam). Then source the bashrc file.

`source etc/bashrc`

# Create an alias

`echo "alias gf52='source $HOME/works/GeoChemFoam-5.2/etc/bashrc'" >> $HOME/.bashrc`

This line means that whenever you start a new terminal window or tab, you should run the alias command associated to GeoChemFoam-5.2. In other words, whenever you start a new terminal, you should run:

`gf52`

# Compiling:

The following command compile the code:
	
`./Allwmake`
		
# Checks

To check that the code has correctly compiled, one can run the checkInstall command:

`./checkInstall.sh`

If the code has compiled correctly, the final line should be:

`Installation successful`


