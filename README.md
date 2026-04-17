#  Mobile Robot Modeling in Simulink

This project implements **mobile robot kinematic models** in MATLAB/Simulink, including:

* Unicycle model
* Differential drive kinematics
* Differential drive dynamic model


## 1. Unicycle Kinematic Model

The unicycle model describes a robot that moves with linear and angular velocity.

### Equations

$$
\dot{x} = v \cos(\theta)
$$

$$
\dot{y} = v \sin(\theta)
$$

$$
\dot{\theta} = \omega
$$

$$
\begin{aligned}
\textbf{States:} \quad x, y &\rightarrow \text{position of the robot} \\
& \theta \rightarrow \text{orientation (heading angle)} \\
& v \rightarrow \text{linear velocity} \\
& \omega \rightarrow \text{angular velocity}
\end{aligned}
$$

### Simulink Model

![Unicycle Model](res/unicycle_model.png)

---

## 2. Differential Drive Kinematics

This model represents a robot with two independently driven wheels.

### Equations

$$
v = \frac{r}{2}(\omega_r + \omega_l)
$$

$$
\omega = \frac{r}{L}(\omega_r - \omega_l)
$$

$$
\dot{x} = v \cos(\theta), \quad
\dot{y} = v \sin(\theta), \quad
\dot{\theta} = \omega
$$

$$
\textbf{Parameters:} \quad
r \rightarrow \text{wheel radius}, \;
L \rightarrow \text{distance between wheels}, \;
\omega_r, \omega_l \rightarrow \text{right and left wheel angular velocities}
$$

### Simulink Model

![Differential Kinematics](res/differential_kinematics_model.png)

---

## 3. Differential Drive Dynamic Model

This extends the kinematic model by including robot dynamics such as forces and inertia.

### Equations
Newton-Euler Dynamic Model:

$$
\begin{aligned}
m(\dot{v} - \omega^2 x_c) &= F_r + F_l \\
I_z \dot{\omega} &= \frac{L}{2}(F_r - F_l)
\end{aligned}
$$

$$
\begin{aligned}
v &= \frac{r}{2}(\omega_r + \omega_l) \\
\omega &= \frac{r}{L}(\omega_r - \omega_l)
\end{aligned}
$$

$$
\begin{aligned}
F_r &= \frac{\tau_r}{r}, \quad F_l = \frac{\tau_l}{r}
\end{aligned}
$$

$$
\begin{aligned}
\dot{x} &= v \cos\theta \\
\dot{y} &= v \sin\theta \\
\dot{\theta} &= \omega
\end{aligned}
$$

$$
\textbf{Parameters: } 
m: \text{mass}, \;
I_z: \text{moment of inertia}, \;
L: \text{wheel separation}, \;
r: \text{wheel radius}
$$
### Simulink Model
![Differential Dynamics](res/differential_dynamics_model.png)

---



##  Note

The velocity commands can be published to turtlebot using ROS2 publish from simulink model as shown below:
![Differential Vel_pub](res/differential_kinematics_model_ros_pub.png)

**The MATLAB version used is R2025b.**



