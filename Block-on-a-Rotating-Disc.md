## Model: Block on a Rotation Disc

(schematic diagram)

This is a nonholonomic system affected by friction, including Coulomb friction with the Stribeck effect, viscous friction, and other constraints.

### Generalised Coordinates
We treat the block as a point mass that slides freely under friction on top of a rotating disc (trace spiral-like paths in the inertial frame).

We describe the position of the block relative to the center of the disc:
- $r(t)$: radial distance of the block from the center of the disc
- $\theta (t)$: angular position of the block relative to the disc

The disc itself rotates with angular coordinate $\phi (t)$, so the total angular position of the block in the inertial frame is:

$$q_1(t)=\phi(t)+\theta(t)$$

### Position in Inertial Frame
The block's position in inertial coordinates:

$$\bar{r}_P=r(t) \begin{bmatrix}
cos(\phi(t)+\theta(t))\\
sin(\phi(t)+\theta(t))
\end{bmatrix}$$

### Velocity in Inertial Frame
Let $\omega(t)=\dot{\phi}(t)$ (disc angular velocity),


### Kinetic Energy

### Potential Energy

### Lagrangian

### Generalised Force: Friction

### Lagrangian Equations

### Equations of Motion