To run the scripts set up a Python 3.7 virtual environment using Miniconda (or any other IDE of your choice).
<br>The steps below are for a Miniconda setup in Windows

## Install Miniconda for Python version 3.7
[Miniconda 3](https://docs.conda.io/en/latest/miniconda.html)

## Create a virtual environment
Open the Anaconda prompt from your start menu

Run these commands in Anaconda prompt

`conda create --name py37 python=3.7`

`conda activate py37`

refer [Conda Cheat Sheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf) for help with additional conda commands.

## Create Code and Data directories

Create Code and Data directories in your Home folder

### Home folder
* windows: C:\Users\USERNAME

* mac: /Users/USERNAME

* linux: /home/USERNAME


## Install Git (Git Bash will be installed too)
[Git](https://git-scm.com/downloads)

**Open Git Bash**

The default location will be Home Directory, to enter into the 'Code' directory run the command

`cd Code`

Clone atreebangalore/ruralwaterlayers repository inside 'Code' dir using

`git clone https://github.com/atreebangalore/ruralwaterLayers.git`

While executing scripts, the scripts will point to atree hence rename the ruralwaterlayers to atree

`mv ruralwaterLayers atree`

## Install Jupyter lab

In order to run the scripts, Jupyterlab needs to be installed. JupyterLab is the latest web-based interactive development environment for notebooks, code, and data. Run the given command using anaconda prompt to install JupyterLab.

`conda install -c conda-forge jupyterlab`

### We are ready to go!!