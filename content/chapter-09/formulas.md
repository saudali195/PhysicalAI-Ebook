## Formulas for Chapter 9

### Social Acceptance Model
$$A = f(C, U, T) = \frac{C \cdot U \cdot T}{C + U + T}$$

Where $A$ is social acceptance, $C$ is perceived capability, $U$ is perceived usefulness, and $T$ is trust in the robot.

### Uncanny Valley Function (Mathematical Representation)
$$U(x) = \begin{cases} 
      0 & x \leq a \\
      -e^{-(x-b)^2/c^2} & a < x < b \\
      1 & x \geq b 
   \end{cases}
$$

Where $x$ is the human likeness of the robot, $a$ is the entry point to the uncanny valley, $b$ is the exit point, and $c$ determines the width of the valley.

### Trust Evolution
$$T(t) = T_0 + (T_{max} - T_0)(1 - e^{-kt})$$

Where $T(t)$ is trust at time $t$, $T_0$ is initial trust, $T_{max}$ is maximum possible trust, and $k$ is the trust evolution rate.

### Communication Effectiveness
$$E = \frac{I - E_d}{I} \times 100\%$$

Where $E$ is communication effectiveness, $I$ is the intended information, and $E_d$ is the information distortion during transmission.

### Engagement Level
$$G = w_1 \cdot V + w_2 \cdot A + w_3 \cdot C$$

Where $G$ is engagement level, $V$ is visual attention, $A$ is auditory attention, $C$ is cognitive engagement, and $w_1, w_2, w_3$ are weighting factors.

### Social Distance
$$D_{social} = \sqrt{(X_h - X_r)^2 + (Y_h - Y_r)^2}$$

Where $(X_h, Y_h)$ is the human's position and $(X_r, Y_r)$ is the robot's position, respecting appropriate social interaction zones.