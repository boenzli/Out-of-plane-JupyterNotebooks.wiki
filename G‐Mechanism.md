## Description
There are two variations of the [G-mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/tree/main/G_mechanism) described in this chapter: either the fracture line continues to the base of the wall or it is stopped at an element such as a floor. The former mechanism involves the overturning of two triangular blocks, while the latter involves the overturning of a central rectangular block in addition to two triangular blocks. 

### Triangular
The triangular G-mechanism is illustrated in the following figures. It is a wall falling out of plane in two blocks about two diagonal axes. The two sides mainly differ in the loads applied to the top of the wall. Since the slab supported by the east wall has a bigger span, the load is higher. The cracks are assumed to pass diagonally through the windows, connecting the upper corner of the facade to the element limiting the fracture (i.e. the floor). 

![Mec_G_3](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/G_mechanism/Mec_G_3.png)
![Mec_G_2](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/G_mechanism/Mec_G_2.png)

The blocks each experience the typical slab and axial loads: $S_1$ and $S_2$ and $P_1$ and $P_2$, respectively. This axial load will impart frictional forces, $F_1$ and $F_2$, that also act on each. Finally, the self-weight of each block, $G_1$ and $G_2$, acts at each centre of gravity.

This variation is included for visualization but the analysis will now continue with the trapezoidal geometry.

### Trapezoidal
The trapezoidal G-mechanism is illustrated in the following figures. It is a wall falling out of plane in three blocks about three rotational axes: two diagonal axes and a base horizontal axis of the centre block. The two sides mainly differ in the loads applied to the top of the wall. Since the slab supported by the east wall has a bigger span, the load is higher. The cracks are assumed to pass diagonally through the windows, connecting the upper corner of the facade to the element limiting the fracture (i.e. the floor). 

![Mec_G_4](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/G_mechanism/Mec_G_4.png)
![Mec_G_5](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/G_mechanism/Mec_G_5.png)

The blocks each experience the typical slab and axial loads: $S_1$, $S_2$, and $S_3$ and $P_1$, $P_2$, and $P_3$, respectively. This axial load will impart frictional forces, $F_1$, $F_2$, and $F_3$, that also act on each. Finally, the self-weight of each block, $G_1$, $G_2$, and $G_3$ acts at each centre of gravity.

## User Inputs
The necessary inputs of the notebook consist of the following parameters:

Wall and window geometry:
* $y_{w,top}$ - Height of free space above window [m]
* $y_{w,bottom}$ - Height of free space below window [m]
* $d_w$ - Horizontal distance between windows [m]
* $h_w$ - Height of the window, y-direction [m]
* $w_w$ - Width of the window, x-direction [m]
* $t$ - Thickness of the wall, z-direction [m]
* $\delta_{max}$ - Maximum drift at centre crack [m]

Material properties:
* $\rho_m$ - Density of the masonry [N/m$^3$]
* $\mu_f$ -  Friction coefficient for the interaction between the slab and masonry [-]

Loads and forces:
* $P_1$ - Vertical load at the top of each triangular block [N]
* $S_1$ - Slab load at the top of each triangular block [N]
* $P_2$ - Vertical load at the top of each triangular block [N]
* $S_2$ - Slab load at the top of each triangular block [N]
* $P_3$ - Vertical load at the top of each triangular block [N]
* $S_3$ - Slab load at the top of each triangular block [N]

The following properties can then be derived:
* The gross volume of the wall
* The net volume of the wall
* The gravity load
* The centre of gravity for each block 

## Equilibrium Formulation
Since multiple axes of rotation are involved in this mechanism, an energy-based approach is taken. The equilibrium is formulated by taking the deformed state and adding an incremental deformation. The energy of each force/load is then calculated, and the sum of the external energy is set equal to the sum of the internal work. 

<img width="485" alt="G_eqm" src="https://github.com/boenzli/Out-of-plane-JupyterNotebooks/assets/115364874/73c9452b-6de5-4dcd-be42-a8ba2112d607">

