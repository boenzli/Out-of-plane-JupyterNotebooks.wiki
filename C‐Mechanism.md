## Description
This [mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/tree/main/C_mechanism) involves the overturning of a building corner around a horizontal hinge, and it is characterized by two diagonal cracks that pass from the tops of two adjacent sides of the structure down to the bottom corner that joins the two sides, as depicted below.

![Mec_C_1](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/C_mechanism/C_Mec_1.png)
![Mec_C_2](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/C_mechanism/C_Mec_2.png)
![Mec_C_3](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/C_mechanism/C_Mec_3.png)

The mechanism is particularly applicable to bell towers, as these slender structures typically are more flexible and prone to OOP rotation. Hence, the following description of the C mechanism will be in the context of a bell tower. 

The cracks likely pass below the window since this area is relatively unloaded compared to its sides. This is because the load is designed to flow through the stiffer components (in this case, the edges of the bell tower) and allow the inclusion of a window; less axial load in this region though increases the risk of OOP failure. 

The walls experience an axial load, $P_1$ and $P_2$, acting on each length, respectively. For example, a bell tower is going to be loaded by the weight of the roof cladding and pinnacle above it. This axial load will impart frictional forces, $F_1$ and $F_2$, that also act on each wall length. Since this friction occurs between the masonry block and the (timber) roof, Almeida (2020) can again be used to find the frictional coefficient. Finally, the self-weight of each wall, $G_1$ and $G_2$, acts at each centre of gravity.

## User Inputs
The necessary inputs of the notebook consist of the following parameters:

Wall geometry:
* $H$ - Total height of the wall [m]
* $L_1$ - Total length of the leftmost wall [m]
* $L_2$ - Total length of the rightmost wall [m]
* $t$ - Thickness of the wall [m]

Window geometry:
* $h_{w1}$ - Height of the window on length $L_1$ [m]
* $w_{w1}$ - Width of the window on length $L_1$ [m]
* $z_{w1}$ - Vertical distance between the bottom of the wall and the bottom corner of the window on length $L_1$ [m]
* $h_{w2}$ - Height of the window on length $L_2$ [m]
* $w_{w2}$ - Width of the window on length $L_2$ [m]
* $z_{w2}$ - Vertical distance between the bottom of the wall and the bottom corner of the window on length $L_2$ [m]

Material properties:
* $\rho_m$ - Density of the masonry [N/m$^3$]
* $\mu_f$ -  Friction coefficient for the interaction between the slab and masonry [-]

Loads and forces:
* $P_1$ - Vertical load at the top of length $L_1$ [N]
* $P_2$ - Vertical load at the top of length $L_2$ [N]

The following properties can then be derived:
* The gross volume of the wall
* The net volume of the wall
* The gravity load
* The centre of gravity for each axis, depending on whether a window is present or not. 

## Equilibrium Formulation
An analysis was conducted considering rotation about both the x-axis and y-axis. While the rigid blocks are likely to be slightly irregular, the shapes are generalized as triangles for simplicity, using the centres of gravity to maintain the characteristics of the actual shapes. A computation of the static equilibrium gives the following equations for the lateral force that would be necessary to overturn the section:

$Q_x = \frac{F_f H + P_1(\frac{t_1}{2}-\Delta) + P_2(\frac{t_2}{2}-\Delta) + G_1(y_{cen,1}-\frac{\Delta}{H}z_{cen,1}) + G_2(y_{cen,2}-\frac{\Delta}{H}z_{cen,2})}{0.5(z_{cen,1}+z_{cen,2})}$

$Q_y = \frac{F_f H + P_1(\frac{t_1}{2}-\Delta) + P_2(\frac{t_2}{2}-\Delta) + G_1(x_{cen,1}-\frac{\Delta}{H}z_{cen,1}) + G_2(x_{cen,2}-\frac{\Delta}{H}z_{cen,2})}{0.5(z_{cen,1}+z_{cen,2})}$

The equilibrium equation is further developed by including the loss of friction as the wall rotates. In other words, for a displacement smaller than the thickness of the wall parallel to the axis of rotation, the lateral force is equal to the full expression. For a displacement larger than the thickness of the wall parallel to the axis of rotation but smaller than the length of the wall perpendicular to the axis of rotation, the connection with the OOP wall is lost and no longer contributes a frictional restraining force. Finally, for the remaining displacements, no friction will restrain the overturning, as both connections are lost. 

The horizontal multiplier is then found through the following equation: 

$\alpha = \left( \frac{Q}{G_1 + G_2} \right) H$

The maximum displacement is computed in a similar manner. 