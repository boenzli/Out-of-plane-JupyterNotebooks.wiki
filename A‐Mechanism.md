## Description
The [A-mechanism](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/tree/main/A_mechanism) consists of a simple wall (with or without openings) turning about its bottom axis. The mechanism is illustrated below.

![Mec_A_1](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/A_mechanism/Mec_A_1.PNG)
![Mec_A_2](https://github.com/boenzli/Out-of-plane-JupyterNotebooks/blob/main/A_mechanism/Mec_A_2.PNG)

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
The calculation of the moment equilibrium now depends on the level of exactness of the calculations chosen. For all the other notebooks a linearized equilibrium will be considered where the vertical lever arms (for the horizontal forces) remain constant and are not reduced by the overturning movement of the wall. For this A-Mechanism, however, both cases, linearized and more detailed, have been calculated to show the effect of the linearization.

### Linearized Lever Arms
For the linearized moment equilibrium the lever arms for the different forces can be calculated as follows:
* $y_F = H$
* $y_Q = COG_{net}$
* $z_P(\delta)=z_S(\delta)=\delta -t/2$
* $z_G(\delta)=(\delta-t)/2$

Note that only the horizontal lever arms (for the vertical forces/loads) change with $\delta$. The others remain constant. Therefore, the equilibrium about the bottom corner of the wall is as follows:

$\sum M_x =-F(\delta)\times y_F + Q \times y_Q + P \times z_P(\delta) + S \times z_S(\delta) + G \times z_G(\delta)=0$

And $Q$ can be calculated as:

$Q= \alpha G= \frac{F(\delta)\times y_F - P \times z_P(\delta) - S \times z_S(\delta) - G \times z_G(\delta)}{y_Q}$

### Exact Lever Arms
To take the increase (only in the beginning) and decay (after $\delta=t/2$) into account, "The behaviour of inverted pendulum structures during earthquakes" by Housner (1963) gives an indication about the lever arm with respect to the turning of the block. The illustration below shows the geometry of the blocks. Note that it is easier to describe the rotation of the block with the angle of rotation $\theta$ that can then be linked to the top displacement.

To calculate the lever arms for the forces applied at the centre of gravity the following steps are necessary:
* $d_G=\sqrt{(t/2)^2+COG_{net}^2}$
* $\beta=cos^{-1}(t/2\:/d_G)$
* $y_Q(\theta)=d_G \times cos(\beta-\theta)$
* The horizontal lever arm for the self-weight is: $z_G(\theta)=d_G \times sin(\theta-\beta)$

To calculate the lever arms for the forces applied at the top centre of the wall the following steps are used:
* $d=\sqrt{(t/2)^2+H^2}$
* $\gamma=cos^{-1}(t/2\:/d)$
* $y_F(\theta)=d \times cos(\beta-\theta)$
* The horizontal lever arm for the vertical loads is: \\ $z_P(\theta)=z_S(\theta)=d_G \times sin(\theta-\gamma)=\delta-t/2$
* The top displacement can be expressed as\\ $\delta=t/2 + d\times sin(\theta-\gamma)$

Finally, the equilibrium can be expressed in the same way as before, but with the lever arms changing for different angles of rotation of the block.
$\sum M_x =-F(\theta)\times y_F(\theta) + Q \times y_Q(\theta) + P \times z_P(\theta) + S \times z_S(\theta) + G \times z_G(\theta)=0$

And $Q$ can be calculated as:
$Q= \alpha G= \frac{F(\theta)\times y_F - P \times z_P(\theta) - S \times z_S(\theta) - G \times z_G(\theta)}{y_Q}$