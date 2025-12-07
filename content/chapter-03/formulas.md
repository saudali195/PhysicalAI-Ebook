## Formulas for Chapter 3

### Moment of Inertia for Common Shapes
For a humanoid robot link, the moment of inertia affects how it responds to applied torques:

Solid cylinder about central axis: $I = \frac{1}{2}mr^2$

Thin rod about center: $I = \frac{1}{12}ml^2$

Rectangular prism about center: $I = \frac{1}{12}m(w^2 + h^2)$

Where $m$ is mass, $r$ is radius, $l$ is length, $w$ is width, and $h$ is height.

### Center of Mass Calculation
$$\vec{R}_{CM} = \frac{1}{M} \sum_{i} m_i \vec{r}_i$$

Where $M$ is the total mass of the system, $m_i$ is the mass of component $i$, and $\vec{r}_i$ is the position vector of component $i$.

### Structural Stress
$$\sigma = \frac{F}{A}$$

Where $\sigma$ is stress, $F$ is applied force, and $A$ is the cross-sectional area.

### Beam Deflection (for limb design)
$$\delta = \frac{FL^3}{3EI}$$

Where $\delta$ is deflection, $F$ is applied force, $L$ is beam length, $E$ is modulus of elasticity, and $I$ is area moment of inertia.

### Static Stability Margin
$$SSM = d_{COM} - d_{support}$$

Where $SSM$ is the Static Stability Margin, $d_{COM}$ is the horizontal distance from center of mass to the edge of the support polygon, and $d_{support}$ is the safety margin for stability.