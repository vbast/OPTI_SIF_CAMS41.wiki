Welcome to the wiki of the **OPTI_SIF_CAMS41** tool !

The tool **OPTI_SIF_CAMS41** is developed in the context of the CAMS-41 project. It is intended to optimize the relationship between the satellite-derived estimates of sun-induced chlorophyll fluorescence (SIF) and the model evaluations of carbon gross primary production (GPP). The SIF data is assumed to be linearly proportional to GPP:

<img src="https://latex.codecogs.com/svg.latex?SIF=a\cdot{GPP}+b"/>.

Parameters <img src="https://latex.codecogs.com/svg.latex?a"/> and <img src="https://latex.codecogs.com/svg.latex?b"/> are considered to be unqie for each plant functional type (PFT) of the model, they are optimized individually per PFT using the pixels with the dominant PFT content. Different options are available for the optimization:

* two optimization algorithms (iterative gradient-based L-BFGS-B method or one-step inverse matrix calculation);
* data smoothing with the running mean window;
* data split into latitude bands (90N-30N, 30N-10S, 10S-90S);
* independent parameter optimization for different seasons (JFD, MAM, JJA, SON).

The tool allows the user to set two different GPP inputs:
* OBS (GPP observations used to optimize equation <img src="https://latex.codecogs.com/svg.latex?SIF=a\cdot{GPP_\mathsf{OBS}}+b"/> and find the optimal values for <img src="https://latex.codecogs.com/svg.latex?a"/> and <img src="https://latex.codecogs.com/svg.latex?b"/>)
* SIM (GPP model simulations to which the optimal relationship is applied: <img src="https://latex.codecogs.com/svg.latex?SIF_\mathsf{SIM}=a\cdot{GPP_\mathsf{SIM}}+b"/>)

After the optimization is done, the tool calculates the differences:

<img src="https://latex.codecogs.com/svg.latex?\Delta{SIF}=SIF-SIF_\mathsf{SIM}"/>,

<img src="https://latex.codecogs.com/svg.latex?\Delta{GPP}=GPP_\mathsf{OBS}-GPP_\mathsf{SIM}"/>,

and compares the latter with the inverse difference:

<img src="https://latex.codecogs.com/svg.latex?\Delta{GPP}_\mathsf{INV}=\frac{\Delta{SIF}}{a}"/>.

When it's not necessary, the two GPP data inputs can be set identical.

**NB: The tool assumes that all input data streams match each other on the temporal and spatial scales. If needed, please extract and/or re-grid the data to fit this condition prior to running the tool.**

Authors: Vladislav Bastrikov, Philippe Peylin<br>Laboratoire des Sciences du Climat et de l’Environnement, Gif-sur-Yvette, France