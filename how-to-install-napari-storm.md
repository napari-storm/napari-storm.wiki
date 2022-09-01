## Requirements
To use napari-storm, all you need is a working python installation, e.g. python 3.8.

The following can be recommended, if python isn't already installed : [[https://www.anaconda.com/products/distribution]].

## Recommended installation method
### Instaling napari storm into a virtual environment
First create a virtual python enviroment in which you want to install napari-storm. This is recommended in case you you might want to install other python based programms and you don't want to override any required packages or run into compatibility errors.
Creating a virtual python enviroment using the anaconda python distribution works as follows: 
Find your anaconda prompt and type in

    conda create --name napari-storm 

This will automatically create the enviroment and install everything necessary for basic python. Next you want to activate the enviroment, so that everything you'll install will be only installed in the enviroment, by typing:
    
    activate napari-storm
    
into the command prompt. If it didn't already install pip and git you want to do this manually, again by simply typing 

    conda install pip

    conda install git

Next step is to decide a directory where you want to copy all the necessary files for napari-storm. Navigate to this directory using the 

    cd C:/WhatEverPathYouChoose/

command. 
You can copy  the `napari-storm` files by cloning the repository, using, e.g. the conda prompt with:

    git clone https://github.com/napari-storm/napari-storm

or by simply downloading the repository from [[https://github.com/napari-storm/napari-storm]]
    
Next, switch to the install directory and install the python package using 

    cd napari-storm

    pip install -e .
    
To start the program, run the napari_start.py, e.g. by navigating in your anaconda prompt to the location of the 
napri_start.py and run it with:

    python.exe napari_start.py 

Or simply start the napari version that was just installed into your environment, e.g. again using the conda prompt:  

    napari 

## Other installation methods
... will follow with the release version ... 