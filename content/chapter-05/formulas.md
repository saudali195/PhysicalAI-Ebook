## Formulas for Chapter 5

### Pinhole Camera Model
$$\begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = K \cdot \begin{bmatrix} R & t \\ 0^T & 1 \end{bmatrix} \cdot \begin{bmatrix} X \\ Y \\ Z \\ 1 \end{bmatrix}$$

Where $(u,v)$ are image coordinates, $K$ is the camera intrinsic matrix, $(R,t)$ represents the extrinsic parameters (rotation and translation), and $(X,Y,Z)$ are 3D world coordinates.

### Depth from Stereo Vision
$$d = \frac{f \cdot B}{x_L - x_R}$$

Where $d$ is depth, $f$ is focal length, $B$ is baseline (distance between cameras), and $(x_L - x_R)$ is disparity between left and right images.

### Sensor Fusion (Kalman Filter Prediction)
$$\hat{x}_{k|k-1} = F_k \hat{x}_{k-1|k-1} + B_k u_k$$
$$P_{k|k-1} = F_k P_{k-1|k-1} F_k^T + Q_k$$

Where $\hat{x}$ is the state estimate, $P$ is the error covariance, $F$ is the state transition model, $B$ is the control-input model, $u$ is the control vector, and $Q$ is the process noise covariance.

### Sensor Accuracy Combination (for N sensors)
$$\frac{1}{\sigma_{combined}^2} = \sum_{i=1}^{N} \frac{1}{\sigma_i^2}$$

Where $\sigma_{combined}$ is the uncertainty of the combined measurement and $\sigma_i$ is the uncertainty of sensor $i$.

### Field of View Calculation
$$FOV = 2 \arctan\left(\frac{d}{2f}\right)$$

Where $FOV$ is the field of view, $d$ is the sensor dimension, and $f$ is the focal length.

### Inertial Navigation Position Update
$$\vec{p}_{new} = \vec{p}_{old} + \vec{v}_{old} \cdot \Delta t + \frac{1}{2} \vec{a} \cdot (\Delta t)^2$$

Where $\vec{p}$ is position, $\vec{v}$ is velocity, $\vec{a}$ is acceleration measured by IMU, and $\Delta t$ is time interval.