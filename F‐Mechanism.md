## Description
The [F-mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/tree/main/F_mechanism) consists of a wall being separated into two blocks by a horizontal crack that each rotates about a different horizontal axis, making them move out-of-plane. The wally remain connected at the location of the centre crack whilst moving out-of-plane. Therefore, the maximum displacement can be found at this location. In the provided code the horizontal crack forms where the thickness of the wall changes. The crack level must be defined manually if the wall has the same thickness over the whole height. It is further important to note that the crack forms in between the two rows of windows not crossing them. The geometry of the mechanism is shown in the figure below.
![Mec_F_1](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/assets/115364874/fb7c9952-89a8-466c-8dd5-030f6e73bd9e)
![Mec_F_2](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/assets/115364874/d1de7b1f-01e6-4f55-bb02-a2c485b92fe5)
The wall is loaded by two vertical forces applied at the top of each block. The first forces, **$P_1$** and **$P_2$**, correspond to the load takedown of any walls above the wall in question, or just another element that does not create horizontal friction. The second forces, **$S_1$** and **$S_2$**, are the loads coming from a slab that is supported by the wall. The difference between the P and S forces is that S is responsible for the floor-to-wall frictions, **$F_1$** and **$F_2$**, helping to restrain the wall. **$F_2$** is therefore calculated as the product of the friction coefficient (between the wall and the slab) and the normal force **$S_2$**. Meanwhile, **$F_1$** is assumed to be as high as necessary to prevent the top corner of the wall from moving (it is assumed that this point is fixed). Estimations for the coefficient can be found in "Characterization of mortar-timber and timber-timber cyclic friction in timber floor connections of masonry buildings" (Almeida 2020).

At the levels of the centre of gravity (COG) of each block the vertical force accounting for the self-weight of the block **$G_1$** and **$G_2$** and the lateral forces representing the earthquake, **$Q_1$** and **$Q_2$**, are applied. In the calculations, the values for **Q** are defined as the product of the horizontal multiplier, $\alpha$, and the self-weight of the wall. The seismic multiplier, $\alpha$, indicates how much of the ground acceleration the wall can resist during an earthquake.

## User Inputs
The inputs are as follows:

Wall geometry:
* $H_1$ - Height of the upper block [m]
* $H_2$ - Height of the lower block [m]
* *L* - Total length of the mechanism [m]
* $t_1$ - Ticknessof the upper block [m]
* $t_2$ - Thickness of the lower block [m]
* $\delta_{max}$ - The maximum horizontal displacement at the location of the crack [m]

Window geometry:
* $h_{w1}$ - The window height of the top row [m]
* $h_{w2}$ - The window height of the bottom row [m]
* $w_{w1}$ - The width of the windows of the top row [m]
* $w_{w2}$ - The width of the windows of the bottom [m]
* $y_{w1}$ - The vertical distance between the bottom of the wall and the bottom corner of the top windows [m]
* $y_{w2}$ - The vertical distance between the bottom of the wall and the bottom corner of the bottom windows [m]
* $n_{w1}$ - The number of windows present in the top row
* $n_{w2}$ - The number of windows present in the bottom row

Material properties:
* $\rho_{masonry}$ - The density of the masonry [N/m$^3$]
* $\mu_f$ -  The friction coefficient for the friction between the slab and masonry [-]

Loads and forces:
* $P_1$ - Vertical load on top of the upper block [N]
* $P_2$ - Vertical load on top of the lower block [N]
* $S_1$ - Slab load acting on top of the upper block [N]
* $S_2$ - Slab load acting on top of the lower block [N]

## Equilibrium Formulation
To develop the pushover curve a moment equilibrium about the bottom and the top axis of rotation is needed. The formulas can be found below:

<img width="355" alt="2024-02-22_11h24_19" src="https://github.com/boenzli/Out-of-plane-JupyterNotebooks/assets/115364874/424c37a5-4e8b-452e-86da-d205e937acb2">
<img width="389" alt="2024-02-22_11h24_35" src="https://github.com/boenzli/Out-of-plane-JupyterNotebooks/assets/115364874/80adce7c-f137-40c0-9f1a-cc5ecace31d2">

By solving the system of equations for $\alpha$ and $F_1$, the pushover curve can be developed. 
