## Formulas for Chapter 2

### Forward Kinematics
$$T = A_1(\theta_1) \cdot A_2(\theta_2) \cdot \ldots \cdot A_n(\theta_n)$$

Where $T$ is the transformation matrix representing the end-effector position and orientation, and $A_i(\theta_i)$ are the individual joint transformation matrices.

### Inverse Kinematics General Form
$$\theta = f^{-1}(x, y, z, \alpha, \beta, \gamma)$$

Where $\theta$ represents the joint angles needed to achieve the desired end-effector position $(x, y, z)$ and orientation $(\alpha, \beta, \gamma)$.

### PID Controller Output
$$u(t) = K_p e(t) + K_i \int_0^t e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

Where $u(t)$ is the control signal, $e(t)$ is the error (difference between desired and actual value), and $K_p$, $K_i$, $K_d$ are the proportional, integral, and derivative gains respectively.

### Newton-Euler Equation for Rotational Motion
$$\tau = I\alpha + \omega \times (I\omega)$$

Where $\tau$ is the torque vector, $I$ is the inertia matrix, $\alpha$ is the angular acceleration, and $\omega$ is the angular velocity vector.

### Homogeneous Transformation Matrix
$$T = \begin{bmatrix}
R & p \\
0^T & 1
\end{bmatrix}$$

Where $R$ is a 3x3 rotation matrix, $p$ is a 3x1 position vector, and $0^T$ is a 1x3 zero vector.