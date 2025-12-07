## Formulas for Chapter 8

### Center of Mass Calculation for Balance
$$\vec{r}_{CM} = \frac{1}{M} \sum_{i} m_i \vec{r}_i$$

Where $M$ is the total mass of the system, $m_i$ is the mass of component $i$, and $\vec{r}_i$ is the position vector of component $i$.

### Static Balance Condition
$$\sum \vec{F} = 0 \quad \text{and} \quad \sum \vec{\tau} = 0$$

Where $\vec{F}$ is force and $\vec{\tau}$ is torque for the system to be in static equilibrium.

### Stability Margin
$$Stability = d_{CoM} - d_{edge}$$

Where $d_{CoM}$ is the horizontal distance from the center of mass projection to the edge of the support polygon, and $d_{edge}$ is the distance to the stability margin.

### Postural Sway Velocity
$$v_{sway} = \frac{d\theta}{dt} = \frac{1}{mgl} \sum \tau_{disturbance}$$

Where $\theta$ is the body angle from vertical, $m$ is mass, $g$ is gravitational acceleration, $l$ is the distance from pivot point to center of mass, and $\tau_{disturbance}$ represents disturbance torques.

### Control System for Postural Stability
$$\tau_{control} = K_p \theta + K_d \frac{d\theta}{dt} + K_i \int_0^t \theta(\tau) d\tau$$

Where $\tau_{control}$ is the control torque applied, $K_p$, $K_d$, and $K_i$ are the proportional, derivative, and integral gains respectively, and $\theta$ is the angle error from vertical.

### Angular Acceleration in Balance Control
$$\ddot{\theta} = \frac{1}{I}(\tau_{control} - \tau_{disturbance} - mgl\sin(\theta))$$

Where $I$ is the moment of inertia, $\tau_{control}$ is the control torque, $\tau_{disturbance}$ is disturbance torque, and the last term represents gravitational torque.