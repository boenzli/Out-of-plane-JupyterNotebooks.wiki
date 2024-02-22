## Out-of-plane Jupyter Notebooks

Authors: Aline Bönzli and Caroline Heitmann

Welcome to our wiki for the analysis of common out-of-plane (OOP) mechanisms! 

In this database, you will find a variety of Jupyter notebooks that describe commonly seen out-of-plane (OOP) mechanisms that occur during seismic events. In masonry buildings, these are some of the most important failure modes to consider, and they are particularly relevant for walls that are not well-connected to the slabs. D'Ayala and Speranza (2003) discussed a complete set of the possible mechanisms in the paper: "Definition of Collapse Mechanisms and Seismic Vulnerability of Historic Masonry Buildings." This paper acts as the main reference for the calculations and assumptions of this report, and it also serves as the naming convention. The mechanisms defined by D'Ayala and Speranza (2002) are shown below (the analysed ones are outlined in red):

![The mechanisms from D'Ayala and Speranza (2002).](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/ChosenOOPmec.png)

In order to quickly assess the capacity of masonry walls to resist forces perpendicular to their plane, it is useful to have a generalized algorithm where input parameters can be easily manipulated. Thus, several notebooks were developed that evaluate the stability of walls for different failure modes, which can then also be used for the assessment of the OOP failure modes. The mechanisms analysed were chosen from their general relevancy and adaptability. 

You can find the notebooks here:
* [A-Mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/wiki/A%E2%80%90mechanism)
* [C-Mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/wiki/C%E2%80%90Mechanism)
* [E-Mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/wiki/E%E2%80%90Mechanism)
* [F-Mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/wiki/F%E2%80%90Mechanism)
* [G-Mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/wiki/G%E2%80%90Mechanism)

## General Modeling Assumptions
The case of a wall turning over can be as simple as it sounds, or its complexity can increase with the consideration of various details and parameters. Thus, the following assumptions are taken to make the analysis as exact as possible while avoiding unnecessary complications:

* The equilibrium position for a given top displacement is calculated using a moment equilibrium for mechanisms A, C, E and F and using an energy-based approach for mechanism G.
* The horizontal force representing the effect of the earthquake is always applied to the centre of gravity of the moving blocks. If the mechanism consists of several blocks moving together, each block will receive its respective horizontal force proportional to its self-weight.
* A methodology is presented in D'Ayala and Speranza (2003) that describes how friction can be considered for the interlocking border blocks of the wall part turning over. Since the brick size is unknown, this friction force is neglected. This leads to a slight underestimation of the OOP resistance of the wall, which makes the calculations slightly more conservative.
* Each wall is only analysed for its behaviour out of its respective plane. Therefore, all in-plane lateral forces will be neglected for the analysis.
* It is assumed that the separated wall blocks move as rigid bodies. This means that the deformation within the body is neglected, as well as toe crushing at the bottom corner about which the rotation happens.
* Calculating the exact vertical lever arm for horizontal forces due to the rotation of the block is found to have a small influence on the pushover curve. Therefore, a linearized approach will be used for the calculation of the pushover curve.