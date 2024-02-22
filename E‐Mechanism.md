## Description
The [E-mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/tree/main/E_mechanism) is nearly identical to the A-mechanism. The difference is that the fracture lines are now at the exterior edges of the windows, instead of at the exterior wall edges. As a result, much of the text below is the same as the A-mechanism. The E-mechanism consists of a simple wall (with or without openings) turning about its bottom axis. The mechanism is illustrated below.

![Mec_A_1](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/E_mechanism/Mec_A_1.PNG)
![Mec_E_1](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/E_mechanism/Mec_E_1.png)

The wall is loaded by two vertical forces applied at the top. The first force **P** corresponds to the load takedown of any walls above the wall in question, or just another element that does not create horizontal friction. The second force **S** is the load coming from a slab that is supported by the wall. The difference between the **P** and **S** forces is that **S** is responsible for the floor-to-wall friction **F** helping to restrain the wall. **F** is therefore calculated as the product of the friction coefficent (between the wall and the slab) and the normal force **S**. Estimations for the coefficient can be found in "Characterization of mortar-timber and timber-timber cyclic friction in timber floor connections of masonry buildings" (Almeida 2020). 

At the level of the centre of gravity (COG) the vertical force accounting for the self-weight of the wall **G** and the lateral force representing the earthquake **Q** are applied. In the calculations, **Q** is defined as the product of the horizontal multiplier, $\alpha$, and the self-weight of the wall. The seismic multiplier, $\alpha$, indicates how much of the ground acceleration the wall can resist during an earthquake. 

## User Inputs
The inputs are as follows:

Wall geometry:
* *H* - Total height of the wall [m]
* *L* - Total length of the mechanism [m]
* *t* - Thickness of the wall [m]
* $\delta_{max}$ - The maximum horizontal displacement at the top of the wall until the connection between the wall and the slab is lost [m]

Window geometry:
* $h_w$ - The window height [m]
* $w_w$ - The width of the window [m]
* $y_w$ - The vertical distance between the bottom of the wall and the bottom corner of the window [m]
* $n_w$ - The number of windows present in the wall

Material properties:
* $\rho_{masonry}$ - The density of the masonry [N/m$^3$]
* $\mu_f$ -  The friction coefficient for the friction between the slab and masonry [-]

Loads and forces:
* $P$ - Vertical load on top of the wall [N]
* $S$ - Slab load acting on top of the wall [N]

## Equilibrium Formulation
The calculation of the moment equilibrium will utilize a linearized equilibrium (the vertical lever arms for the horizontal forces remain constant and are not reduced by the overturning movement of the wall).

The lever arms for the different forces can be calculated as follows:
* $y_F = H$
* $y_Q = COG_{net}$
* $z_P(\delta)=z_S(\delta)=\delta -t/2$
* $z_G(\delta)=(\delta-t)/2$

Note that only the horizontal lever arms (for the vertical forces/loads) change with $\delta$. The others remain constant. Therefore, the equilibrium about the bottom corner of the wall is as follows:

$\sum M_x =-F(\delta)\times y_F + Q \times y_Q + P \times z_P(\delta) + S \times z_S(\delta) + G \times z_G(\delta)=0$

And $Q$ can be calculated as:

$Q= \alpha G= \frac{F(\delta)\times y_F - P \times z_P(\delta) - S \times z_S(\delta) - G \times z_G(\delta)}{y_Q}$
