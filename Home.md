## What is COSMOSS

COSMOSS is a Coupled OScillator MOdel Spectrum Simulator  

<img src="./img/COSMOSS_Logo.png" alt="Logo" width="150" height="150" align="right">

COSMOSS is a Matlab based spectral simulation package. The simulation focuses on vibrational excitations, where each of the locally excited modes is treated as a harmonic oscillator (ωi) that coupled (βij) to each other. In order to simulate 2D spectra, we add the anharmonic shift (Δ) in the Hamiltonian (H). 

<img src="./img/Hamiltonian.jpg" alt="Logo" width="400" height="50" align="center">



## GUIs
There are three major GUIs of COSMOSS:
1. [Main GUI](Main-GUI): Spectrum simulation (COSMOSS.m)
2. [Model_GUI](Structure-Model): Molecule construction (Model_XXX.m)
3. Modes_GUI: Mode Visualization (Plot_Mode.m)


## Working flow 

* Run COSMOSS.m
* Constructing a model structure
* Adjusting simulation parameters
* Do simulation

A typical working flow starts from initiating COSMOSS.m, which brings up the [Main GUI](Main-GUI). On the top-left of the [Main GUI](Main-GUI), one can select a molecule construction model, which will bring up a Model_GUI associated with the selected model. In the  Model_GUI one can construct a molecule with some optional parameters. One can also visualize the molecule to confirm the structure. At this point, one can start to simulate spectrum by clicking on the button on the corresponding Model_GUI. If one needs to visualize the vibrational modes, the Modes_GUI can be brought up by clicking the "Plot Modes" button on Model GUI.