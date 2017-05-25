Main GUI taking care of all the spectrum simulation with constructed molecule. One can select structure construction model and bring up the [Model GUI](Structure Model) by clicking "Select Structure Model" button on the top left cornor.

There are 6 buttons at the bottom row:
1.  FTIR: simulate  FTIR (PlotFTIR.m)
2.   SFG: simulate   SFG (OneDSFG_Main.m)
3.  2DIR: simulate  2DIR (TwoDIR_Main.m)
4. 2DSFG: simulate 2DSFG (TwoDSFG_Main.m)
5. AR SFG: update simualted SFG spectrum using orientation from a exernal sensor (Still in beta version) 
6. Export Handle: export simulation data to work space.


Once the molecule is constructed the title of the main GUI will change accordingly (i.e. COSMOS: Model_XXX). 


<figure>
  <img src="/uploads/50890a25fcc2a9cbb6591dd8a922faab/COSMOSS_Main_GUI_v1.7.4.png" alt="Main_GUI" height="420" width="420">
  <br>
  <figcaption>Fig1. - Main GUI.</figcaption>
</figure>

<br>
There are 7 panels in the main GUI:
1. [Structure model selection panel](Structure Model)
2. [Hamiltonian & Feynmann pathways panel](Molecule Response)
3. Sample symmetry panel
4. Experimental parameters panel
5. Ensemble average panel
6. Figure setting panel
7. Spectral anaylsis tools panel