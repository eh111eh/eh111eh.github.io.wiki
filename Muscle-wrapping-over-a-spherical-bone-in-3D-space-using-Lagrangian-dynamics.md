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

```python

```