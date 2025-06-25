## Model: Muscle wrapping over a spherical bone in 3D space using Lagrangian dynamics
![IMG_5752](https://github.com/user-attachments/assets/989cb831-04ce-4165-819e-c2fbdd9d100e)

- The bone is a fixed sphere of radius $R$ centred at the origin $O=(0,0,0)$.
- The muscle originates from point $A \in \mathbb{R}^3$ and inserts at point $B \in \mathbb{R}^3$.
- The wrapping point $P(t)$ lies on the sphere and defines where the muscle path contracts the bone.

We assume that the muscle wraps smoothly over the bone, forming a geodesic on the sphere surface between the tangents from $A$ and $B$.

### Generalised Coordinates
Since the wrapping point can be described in spherical coordinates:

$$P(\theta(t), \phi(t))=R \begin{bmatrix}
\sin{\theta(t)}\cos{\phi(t)}\\
\sin{\theta(t)}\sin{\phi(t)}\\
\cos{\theta(t)}
\end{bmatrix}$$

the genralised coordinates are $q(t)=(\theta(t), \phi(t))$

### Constraint
The constraint is that the point $P$ must always on the surface of the sphere:

$$|P(t)|^2 = R^2$$

We assume the muscle path is composed of three segments:
- From $A$ to a tangent point $T_A$ on the sphere.
- Along a geodesic on the sphere from $T_A$ to $T_B$.
- From $T_B$ to $B$.
Here, tangent points must lie on the sphere and the lines $\bar{AT_A}$ and $\bar{BT_B}$ should be tangent to the sphere.

### Geodesic on a sphere

The muscle wraps over the shortest path (great circle arc) on the sphere between the two tangent points $T_A$ and $T_B$. Let $u, v \in \mathbb{S}^2 \subset \mathbb{R}^3$ be unit vectors from the origin to the tangent points. Then the geodesic arc length is

$$L_{wrap} = R \cdot \arccos{(u \cdot v)}$$

### Muscle path length
The total muscle path length $L_{tot}$ is:

$$L_{tot}(\theta, \phi)=|A-T_A|+R \cdot \arccos{(u \cdot v)} + |B-T_B|$$

### Muscle force and direction

Let $T$ be the muscle tension, at each point where the muscle contacts the sphere, the force applied is tangent to the path (=normal to the surface). The force is composed into two:
- $T_{in}$: incoming tension from $A$ to $T_A$
- $T_{out}$: outgoing tension from $B$ to $T_B$

$$F = T_{in} + T_{out}$$

### Lagrangian
Assuming unit mass at $P$,

![IMG_5749](https://github.com/user-attachments/assets/0e9a6508-55c8-41d2-a40d-9d2ff9839af1)

so kinetic energy in spherical coordinates is

$$T = \frac{1}{2}m (R^2 \dot{\theta}^2+R^2 \sin^2 \theta \dot{\phi}^2)$$.

And potential energy is

$$V=\frac{1}{2}k(L_{tot}-L_0)^2$$,

where L_0 is rest length.

Therefore,
$$\mathcal{L(\theta, \phi, \dot{\theta}, \dot{\phi})}=T-V=\frac{1}{2}mR^2 (\dot{\theta}^2+ \sin^2 \theta \dot{\phi}^2)-\frac{1}{2}k(L_{tot}-L_0)^2$$

### Equations of motion
Using Euler-Lagrangian equations:

$$\frac{d}{dt}(\frac{\partial L}{\partial \dot{q_i}})-\frac{\partial L}{\partial q_i}=0$$

For $q_1 = \theta$:
![IMG_5750](https://github.com/user-attachments/assets/617b5815-a987-46d0-a8e3-2b539dd98963)

For $q_2=\phi$:
![IMG_5751](https://github.com/user-attachments/assets/33b20765-24e6-4142-a3a2-f2322d1bc788)

We get coupled second-order ODEs here.

### Code

Here's a quick draft I’ve written for this system. As we can see from the result below the code, there are some issues—such as nan in the equations of motion and messy expressions—though I believe they're mathematically correct. More fixes and exploration are needed, but this could be a good starting point.

```python
from sympy import symbols, sin, cos, sqrt, acos, simplify, init_printing, simplify, pprint
from sympy.physics.mechanics import WrappingSphere
from sympy.physics.mechanics import *

init_printing(use_unicode=True)

# Generalised coordinates and their derivatives
t = symbols('t')
theta, phi = dynamicsymbols('theta phi')
dtheta, dphi = dynamicsymbols('theta phi', 1)

# Constants
R, m, k, L0 = symbols('R m k L0', positive=True)
Ax, Ay, Az, Bx, By, Bz = symbols('Ax Ay Az Bx By Bz')

# Reference frame and points
N = ReferenceFrame('N')
O = Point('O')
O.set_vel(N, 0)

# Wrapping sphere
sphere = WrappingSphere(R, O)

# Wrapping point on the sphere in spherical coordinates
P = Point('P')
x = R * sin(theta) * cos(phi)
y = R * sin(theta) * sin(phi)
z = R * cos(theta)
P.set_pos(O, x*N.x + y*N.y + z*N.z)

# Velocity of the wrapping point
P.set_vel(N, P.pos_from(O).diff(t, N))

# Kinetic energy
T = simplify(1/2 * m * dot(P.vel(N), P.vel(N)))

# Muscle origin and insertion points fixed in space
Ax, Ay, Az = symbols('Ax Ay Az')
Bx, By, Bz = symbols('Bx By Bz')
A = Point('A')
B = Point('B')
A.set_pos(O, Ax*N.x + Ay*N.y + Az*N.z)
B.set_pos(O, Bx*N.x + By*N.y + Bz*N.z)

# Tangent vectors to sphere from A and B, approximated by normalising vectors from A and B to P
TA_vec = P.pos_from(A)
TB_vec = P.pos_from(B)
TA = Point('TA')
TB = Point('TB')
TA.set_pos(O, P.pos_from(O))
TB.set_pos(O, P.pos_from(O))

# Unit vectors on the sphere
u = TA.pos_from(O).normalize()
v = TB.pos_from(O).normalize()

# Geodesic length
L_wrap = R * acos(dot(u, v))

# Muscle path length
L_tot = sqrt(dot(TA_vec, TA_vec)) + L_wrap + sqrt(dot(TB_vec, TB_vec))

# Potential energy due to muscle stretch
V = 1/2 * k * (L_tot - L0)**2

# Lagrangian
Lag = T - V

# Lagrange
LM = LagrangesMethod(Lag, [theta, phi])
eqns = LM.form_lagranges_equations()

# ------- Or we can define a function for Euler-Lagrange of q -------
#def euler_lagrange(L, q, dq):
#    dL_dq = simplify(diff(L, q))
#    dL_ddq = simplify(diff(L, dq))

#    ddt_dL_ddq = simplify(diff(dL_ddq, t))
    
#    EL_eq = simplify(ddt_dL_ddq - dL_dq)
#    return dL_dq, dL_ddq, ddt_dL_ddq, EL_eq

# For theta
#dL_dtheta, dL_ddtheta, ddt_dL_ddtheta, EL_theta = euler_lagrange(Lag, theta, dtheta)

# For phi
#dL_dphi, dL_ddphi, ddt_dL_ddphi, EL_phi = euler_lagrange(Lag, phi, dphi)

# Display results
print("Kinetic Energy:")
pprint(T, use_unicode=True)
print("\nPotential Energy:")
pprint(V, use_unicode=True)
print("\nLagrangian:")
pprint(Lag, use_unicode=True)
print("\nEquations of Motion:")
for eq in eqns:
    pprint(simplify(eq), use_unicode=True)
```
This gives
```
Kinetic Energy:
         ⎛                     2             2⎞
     2   ⎜   2       ⎛d       ⎞    ⎛d       ⎞ ⎟
0.5⋅R ⋅m⋅⎜sin (θ(t))⋅⎜──(φ(t))⎟  + ⎜──(θ(t))⎟ ⎟
         ⎝           ⎝dt      ⎠    ⎝dt      ⎠ ⎠

Potential Energy:
                                                                                                              ↪
      ⎛            ⎛                      2    2          2                                                   ↪
      ⎜            ⎜                     R ⋅sin (φ(t))⋅sin (θ(t))                                             ↪
0.5⋅k⋅⎜-L₀ + R⋅acos⎜─────────────────────────────────────────────────────────────────── + ─────────────────── ↪
      ⎜            ⎜ 2    2          2          2    2          2          2    2          2    2          2  ↪
      ⎝            ⎝R ⋅sin (φ(t))⋅sin (θ(t)) + R ⋅sin (θ(t))⋅cos (φ(t)) + R ⋅cos (θ(t))   R ⋅sin (φ(t))⋅sin ( ↪

↪                                                                                                             ↪
↪    2    2          2                                                           2    2                       ↪
↪   R ⋅sin (θ(t))⋅cos (φ(t))                                                    R ⋅cos (θ(t))                 ↪
↪ ──────────────────────────────────────────────── + ──────────────────────────────────────────────────────── ↪
↪          2    2          2          2    2          2    2          2          2    2          2          2 ↪
↪ θ(t)) + R ⋅sin (θ(t))⋅cos (φ(t)) + R ⋅cos (θ(t))   R ⋅sin (φ(t))⋅sin (θ(t)) + R ⋅sin (θ(t))⋅cos (φ(t)) + R  ↪

↪                                                                                                             ↪
↪            ⎞      ________________________________________________________________________________________  ↪
↪            ⎟     ╱                              2                                2                      2   ↪
↪ ───────────⎟ + ╲╱  (-Ax + R⋅sin(θ(t))⋅cos(φ(t)))  + (-Ay + R⋅sin(φ(t))⋅sin(θ(t)))  + (-Az + R⋅cos(θ(t)))    ↪
↪     2      ⎟                                                                                                ↪
↪ ⋅cos (θ(t))⎠                                                                                                ↪

↪                                                                                               2
↪      ________________________________________________________________________________________⎞ 
↪     ╱                              2                                2                      2 ⎟ 
↪ + ╲╱  (-Bx + R⋅sin(θ(t))⋅cos(φ(t)))  + (-By + R⋅sin(φ(t))⋅sin(θ(t)))  + (-Bz + R⋅cos(θ(t)))  ⎟ 
↪                                                                                              ⎟ 
↪                                                                                              ⎠ 

Lagrangian:
                                                                                                              ↪
         ⎛                     2             2⎞         ⎛            ⎛                      2    2          2 ↪
     2   ⎜   2       ⎛d       ⎞    ⎛d       ⎞ ⎟         ⎜            ⎜                     R ⋅sin (φ(t))⋅sin  ↪
0.5⋅R ⋅m⋅⎜sin (θ(t))⋅⎜──(φ(t))⎟  + ⎜──(θ(t))⎟ ⎟ - 0.5⋅k⋅⎜-L₀ + R⋅acos⎜─────────────────────────────────────── ↪
         ⎝           ⎝dt      ⎠    ⎝dt      ⎠ ⎠         ⎜            ⎜ 2    2          2          2    2      ↪
                                                        ⎝            ⎝R ⋅sin (φ(t))⋅sin (θ(t)) + R ⋅sin (θ(t) ↪

↪                                                                                                             ↪
↪                                                      2    2          2                                      ↪
↪ (θ(t))                                              R ⋅sin (θ(t))⋅cos (φ(t))                                ↪
↪ ──────────────────────────── + ─────────────────────────────────────────────────────────────────── + ────── ↪
↪      2          2    2          2    2          2          2    2          2          2    2          2     ↪
↪ )⋅cos (φ(t)) + R ⋅cos (θ(t))   R ⋅sin (φ(t))⋅sin (θ(t)) + R ⋅sin (θ(t))⋅cos (φ(t)) + R ⋅cos (θ(t))   R ⋅sin ↪

↪                                                                                                             ↪
↪                       2    2                                 ⎞      _______________________________________ ↪
↪                      R ⋅cos (θ(t))                           ⎟     ╱                              2         ↪
↪ ─────────────────────────────────────────────────────────────⎟ + ╲╱  (-Ax + R⋅sin(θ(t))⋅cos(φ(t)))  + (-Ay  ↪
↪ 2          2          2    2          2          2    2      ⎟                                              ↪
↪  (φ(t))⋅sin (θ(t)) + R ⋅sin (θ(t))⋅cos (φ(t)) + R ⋅cos (θ(t))⎠                                              ↪

↪                                                                                                             ↪
↪ _________________________________________________      ____________________________________________________ ↪
↪                         2                      2      ╱                              2                      ↪
↪ + R⋅sin(φ(t))⋅sin(θ(t)))  + (-Az + R⋅cos(θ(t)))   + ╲╱  (-Bx + R⋅sin(θ(t))⋅cos(φ(t)))  + (-By + R⋅sin(φ(t)) ↪
↪                                                                                                             ↪
↪                                                                                                             ↪

↪                                      2
↪ ____________________________________⎞ 
↪            2                      2 ⎟ 
↪ ⋅sin(θ(t)))  + (-Bz + R⋅cos(θ(t)))  ⎟ 
↪                                     ⎟ 
↪                                     ⎠ 

Equations of Motion:
nan
  ⎛    ⎛               2                                         ⎞    _______________________________________ ↪
  ⎜    ⎜              d                         d        d       ⎟   ╱                             2          ↪
R⋅⎜R⋅m⋅⎜1.0⋅sin(θ(t))⋅───(φ(t)) + 2.0⋅cos(θ(t))⋅──(φ(t))⋅──(θ(t))⎟⋅╲╱  (Ax - R⋅sin(θ(t))⋅cos(φ(t)))  + (Ay -  ↪
  ⎜    ⎜                2                       dt       dt      ⎟                                            ↪
  ⎝    ⎝              dt                                         ⎠                                            ↪
───────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
                                                                                                              ↪
                                                                                                              ↪
                                                                                                              ↪

↪ ______________________________________________    _________________________________________________________ ↪
↪                       2                     2    ╱                             2                            ↪
↪ R⋅sin(φ(t))⋅sin(θ(t)))  + (Az - R⋅cos(θ(t)))  ⋅╲╱  (Bx - R⋅sin(θ(t))⋅cos(φ(t)))  + (By - R⋅sin(φ(t))⋅sin(θ( ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪ ─────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪                                                                                                             ↪

↪ ____________________________         ⎛                                  ___________________________________ ↪
↪     2                     2          ⎜                                 ╱                             2      ↪
↪ t)))  + (Bz - R⋅cos(θ(t)))   - 1.0⋅k⋅⎝(-Ax⋅sin(φ(t)) + Ay⋅cos(φ(t)))⋅╲╱  (Bx - R⋅sin(θ(t))⋅cos(φ(t)))  + (B ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪ ─────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
↪                                               _____________________________________________________________ ↪
↪                                              ╱                             2                                ↪
↪                                            ╲╱  (Ax - R⋅sin(θ(t))⋅cos(φ(t)))  + (Ay - R⋅sin(φ(t))⋅sin(θ(t))) ↪

↪ __________________________________________________                                     ____________________ ↪
↪                           2                     2                                     ╱                     ↪
↪ y - R⋅sin(φ(t))⋅sin(θ(t)))  + (Bz - R⋅cos(θ(t)))   + (-Bx⋅sin(φ(t)) + By⋅cos(φ(t)))⋅╲╱  (Ax - R⋅sin(θ(t))⋅c ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪ ─────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
↪ ________________________    _______________________________________________________________________________ ↪
↪ 2                     2    ╱                             2                               2                  ↪
↪   + (Az - R⋅cos(θ(t)))  ⋅╲╱  (Bx - R⋅sin(θ(t))⋅cos(φ(t)))  + (By - R⋅sin(φ(t))⋅sin(θ(t)))  + (Bz - R⋅cos(θ( ↪

↪ _________________________________________________________________⎞ ⎛         ______________________________ ↪
↪          2                               2                     2 ⎟ ⎜        ╱                             2 ↪
↪ os(φ(t)))  + (Ay - R⋅sin(φ(t))⋅sin(θ(t)))  + (Az - R⋅cos(θ(t)))  ⎠⋅⎝-L₀ + ╲╱  (Ax - R⋅sin(θ(t))⋅cos(φ(t)))  ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪ ─────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
↪ ______                                                                                                      ↪
↪     2                                                                                                       ↪
↪ t)))                                                                                                        ↪

↪ _______________________________________________________      ______________________________________________ ↪
↪                                2                     2      ╱                             2                 ↪
↪  + (Ay - R⋅sin(φ(t))⋅sin(θ(t)))  + (Az - R⋅cos(θ(t)))   + ╲╱  (Bx - R⋅sin(θ(t))⋅cos(φ(t)))  + (By - R⋅sin(φ ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪ ─────────────────────────────────────────────────────────────────────────────────────────────────────────── ↪
↪                                                                                                             ↪
↪                                                                                                             ↪
↪                                                                                                             ↪

↪ _______________________________________⎞⎞          
↪                2                     2 ⎟⎟          
↪ (t))⋅sin(θ(t)))  + (Bz - R⋅cos(θ(t)))  ⎠⎟⋅sin(θ(t))
↪                                         ⎟          
↪                                         ⎠          
↪ ───────────────────────────────────────────────────
↪                                                    
↪                                                    
↪                                                    

```
