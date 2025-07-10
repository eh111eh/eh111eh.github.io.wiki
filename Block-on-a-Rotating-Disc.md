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

### Code

```python
import sympy as sm
import sympy.physics.mechanics as me
# from sympy import *
# from sympy.physics.mechanics import CoulombKineticFriction
# me.init_vprinting()

# Setup
t = sm.Symbol('t')
r, theta = me.dynamicsymbols('r, theta')
r_dot, theta_dot = me.dynamicsymbols('r, theta', 1)

# Parameters
m, omega = sm.symbols('m omega')
mu_kr, mu_sr, vr_s, br = sm.symbols('mu_kr mu_sr v_sr b_r')
mu_kt, mu_st, vt_s, bt = sm.symbols('mu_kt mu_st v_st b_t')
F_nr, F_nt = sm.symbols('F_nr F_nt', positive=True)  # normal forces

# Inertial Frame and Points
N = me.ReferenceFrame('N')
O = me.Point('O')
O.set_vel(N, 0)

# Rotating disc frame A
A = N.orientnew('A', 'Axis', [omega * t, N.z])
A.set_ang_vel(N, omega * N.z)

# Block position on disc
P = O.locatenew('P', r * sm.cos(theta) * A.x + r * sm.sin(theta) * A.y)
P.set_vel(N, P.pos_from(O).dt(N)) # velocity in inertial frame
P.set_vel(A, P.vel(N).express(A))
# print(P.pos_from(O))

# Particle
block = me.Particle('Block', P, m)

# Lagrangian
L = me.Lagrangian(N, block)  # T - V automatically computed

# Custom Pathway
class SlidingPathway(me.PathwayBase):
    def __init__(self, fixed_point, contact_point, frame):
        self.fixed_point = fixed_point
        self.contact_point = contact_point
        self.frame = frame

    @property
    def length(self):
        return self.contact_point.pos_from(self.fixed_point).magnitude()

    @property
    def extension_velocity(self):
        return self.contact_point.vel(self.frame).magnitude()

    def to_loads(self, force):
        direction = self.contact_point.vel(self.frame).normalize()
        force = self.extension_velocity * force
        return [
            me.Force(self.fixed_point, -force * direction),
            me.Force(self.contact_point, force * direction)
        ]

# Radial Friction Pathway
radial_pathway = SlidingPathway(O, P, A)
radial_friction = me.CoulombKineticFriction(mu_kr, F_nr, radial_pathway,
                                            mu_s=mu_sr, v_s=vr_s, sigma=br)

# Tangential Friction Pathway
# Construct a dummy point slightly ahead in theta direction
dtheta = sm.Symbol('dtheta')  # small angle increment
Q = O.locatenew('Q', r * sm.cos(theta + dtheta) * A.x + r * sm.sin(theta + dtheta) * A.y)
Q.set_vel(N, Q.pos_from(O).dt(N))
Q.set_vel(A, Q.vel(N).express(A))

tangent_pathway = SlidingPathway(Q, P, A)
tangent_friction = me.CoulombKineticFriction(mu_kt, F_nt, tangent_pathway,
                                             mu_s=mu_st, v_s=vt_s, sigma=bt)

# Friction Loads
loads = radial_friction.to_loads() + tangent_friction.to_loads()

# Generalised coordinates and speeds
coordinates = [r, theta]
speeds = [r.diff(t), theta.diff(t)]

# Lagrange's Method
lagranges_method = me.LagrangesMethod(L, coordinates, forcelist=loads, frame=N)
lagranges_method.form_lagranges_equations()

# Output Equations of Motion
print("\nLagrangian L:")
sm.pprint(L)

print("\nEquations of Motion:")
for i, eq in enumerate(lagranges_method.eom, start=1):
    print(f"\nEquation of Motion {i}:")
    print(eq)
```

Output

```
Lagrangian L:
  ⎛                                                                  2                                                                    2⎞
  ⎜⎛                                   d                    d       ⎞    ⎛                                  d                    d       ⎞ ⎟
m⋅⎜⎜-ω⋅r(t)⋅sin(θ(t)) - r(t)⋅sin(θ(t))⋅──(θ(t)) + cos(θ(t))⋅──(r(t))⎟  + ⎜ω⋅r(t)⋅cos(θ(t)) + r(t)⋅cos(θ(t))⋅──(θ(t)) + sin(θ(t))⋅──(r(t))⎟ ⎟
  ⎝⎝                                   dt                   dt      ⎠    ⎝                                  dt                   dt      ⎠ ⎠
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
                                                                     2                                                                      
```
Lagrangian output matches the theoretical expectation, but eom outputs are TOO LONG, which should be investigated further.