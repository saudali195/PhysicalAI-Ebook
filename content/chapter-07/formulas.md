## Formulas for Chapter 7

### Zero Moment Point (ZMP) Calculation
$$ZMP_x = \frac{\sum_i (F_{z,i} \cdot y_i - M_{y,i})}{\sum_i F_{z,i}}$$
$$ZMP_y = \frac{\sum_i (-F_{z,i} \cdot x_i + M_{x,i})}{\sum_i F_{z,i}}$$

Where $F_{z,i}$ is the vertical force, $M_{x,i}$ and $M_{y,i}$ are moments, and $(x_i, y_i)$ are the positions of the force application points.

### Inverted Pendulum Model
$$\ddot{x} = \frac{g}{h}(x - z_x)$$

Where $x$ is the center of mass position, $z_x$ is the ZMP position, $h$ is the height of the center of mass, and $g$ is gravitational acceleration.

### Linear Inverted Pendulum (LIP) Model
$$\ddot{x} = \omega^2(x - x_d)$$

Where $\omega = \sqrt{g/h}$ and $x_d$ is the desired position.

### Capture Point
$$p_{capture} = x + \frac{v}{\omega}$$

Where $x$ is the center of mass position, $v$ is the velocity, and $\omega$ is the natural frequency of the pendulum.

### Foot Placement for Balance
$$x_{foot} = x_{desired} - \frac{v}{\omega}$$

Where $x_{foot}$ is the required foot placement position to stop safely.

### Static Stability Margin
$$SSM = d_{edge} - d_{ZMP}$$

Where $d_{edge}$ is the distance to the edge of the support polygon and $d_{ZMP}$ is the distance from the center of the support polygon to the ZMP.

### Gait Parameter Calculation
$$Step Length = V_{desired} \cdot T_{step}$$
$$Step Width = W_{default} \cdot (1 + K_{feedback} \cdot Error_{lateral})$$

Where $T_{step}$ is the step duration, and $K_{feedback}$ is a feedback gain.