COSMOSS is Coupled OScillator MOdel Spectrum Simulator  

There are three major GUIs of COSMOSS:
1. [Main GUI](Main_GUI): Spectrum simulation (COSMOSS.m)
2. Model_GUI: Molecule construction (Model_XXX.m)
3. Modes_GUI: Mode Visualization (Plot_Mode.m)

A typical working flow starts from initiating COSMOSS.m, whcih brings up the Main_GUI. On the top-left of the Main GUI, one can select a molecule construction model, which will bring up a Model_GUI associated with the seleted model. In the  Model_GUI one can construct a molecule with some optinal parameters. One can also visulize the molecule to confirm the structure. At this point, one can start to simulate spectrum by clicking on the button on the corresponding Model_GUI. If one need to visualize the vibrational modes, the Modes_GUI can be brough up by clicking the "Plot Modes" button on Model GUI.


<figure>
  <img src="/uploads/50890a25fcc2a9cbb6591dd8a922faab/COSMOSS_Main_GUI_v1.7.4.png" alt="Main_GUI" height="420" width="420">
  <br>
  <figcaption>Fig1. - Main GUI.</figcaption>
</figure>