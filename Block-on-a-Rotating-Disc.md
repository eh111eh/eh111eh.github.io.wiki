## Model: Block on a Rotation Disc

![IMG_5928](https://github.com/user-attachments/assets/0af8e7e2-3399-49ff-9da0-71b1377d092b)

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
![IMG_5927](https://github.com/user-attachments/assets/b5bd85ae-c023-4183-80ac-fffc433b094b)

### Kinetic Energy
$$|\bar{v}_P|^2=\dot{r}^2+r^2(\dot{\phi}+\dot{\theta})^2$$

So kinetic energy of the block will be

$$T=\frac{1}{2}m(\dot{r}^2+r^2(\dot{\phi}+\dot{\theta})^2)$$

Here, since we assume the disc rotates at a constant angular rate $\phi(t)=\omega t$, $\dot{\phi}=\omega$, hence, we get

$$T=\frac{1}{2}m(\dot{r}^2+r^2(\omega+\dot{\theta})^2)$$

### Potential Energy

Assuming horizontal plane, there is no gravitational potential, therefore,

$$V=0$$

### Lagrangian

$$L(r, \theta, \dot{r}, \dot{\theta})=T-V=\frac{1}{2}m(\dot{r}^2+r^2(\omega+\dot{\theta})^2)$$

### Generalised Force: Friction

Assuming friction acts between the disc and the block, opposing relative velocity of block in disc frame, we get tangential relative velocity $r \dot{\theta}$ and radial relative velocity $\dot{r}$.

So, when combining Coulomb + Stribeck + viscous friction in both radial and tangential directions, we get:

#### Tangential friction:

$$F_\theta=-sgn(\dot{\theta}) [F_{c\theta}+(F_{s\theta}-F_{c\theta}) e^{-(|r\dot{\theta}|/v_{s\theta})^2}] - b_\theta r \dot{\theta}$$

$\rightarrow$ Generalised torque about center is $Q_\theta=r F_\theta$

#### Radial friction:

$$F_r=-sgn(\dot{r}) [F_{cr}+(F_{sr}-F_{cr}) e^{-(|\dot{r}|/v_{sr})^2}] - b_r\dot{r}$$

$\rightarrow$ Generalised force is $Q_r=F_r$

### Lagrangian Equations

#### Radial equation $r(t)$

$$\frac{d}{dt}(m\dot{r})-mr(\omega + \dot{\theta})^2 = Q_r \Rightarrow m\ddot{r}-mr(\omega+\dot{\theta})^2=F_r$$

#### Tangential equation $\theta(t)$

$$\frac{d}{dt}(mr^2 (\omega+\dot{\theta})) = Q_\theta \Rightarrow m(2r\dot{r}(\omega+\dot{\theta})+r^2 \ddot{\theta})=rF_\theta$$

### Equations of Motion

#### Radial

$$m\ddot{r}=mr(\omega+\dot{\theta})^2+F_r$$

#### Angular

$$m(2r\dot{r}(\omega+\dot{\theta})+r^2 \ddot{\theta})=rF_\theta$$

We get nonlinear coupled ODEs in $r(t)$, $\theta (t)$, with friction terms.

