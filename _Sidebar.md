# Welcome to the Rural water layers wiki!

The Rural Water Repository has a bunch of scripts for different types of layers. Those scripts are used when the layer is being created/re-created, if the parameters needs to be changed, getting a layer for different year, etc. The pre-processed layers are required for the Rural Water Security Plugin.

To run the scripts setting up the Python 3.7 environment using Miniconda.

## Install Python 3.7
[Python 3.7](https://www.python.org/downloads/release/python-370/)

## Install Miniconda for Python version 3.7
[Miniconda 3](https://docs.conda.io/en/latest/miniconda.html)

## Open Anaconda Prompt (miniconda3) and create a virtual environment

Run these commands in Anaconda prompt

`conda create --name py37 python=3.7`

`activate py37`

refer [Conda Cheat Sheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf)

**Home directories for different OS**

* windows: C:\Users\USERNAME

* mac: /Users/USERNAME

* linux: /home/USERNAME

**Create directory named 'Code' and 'Data' in Home Directory using (Anaconda prompt)**

`mkdir Code`

`mkdir Data`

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