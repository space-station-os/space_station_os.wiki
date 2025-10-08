# Guidance, Navigation & Control (GNC)

## 1. Introduction to GNC

### 1.1 What is GNC?

**Guidance, Navigation, and Control (GNC)** is the subsystem that figures out **where the spacecraft is**, **where it should go**, and **how to get it there**—safely and precisely.

* **Guidance**: computes desired paths, pointing targets, and manoeuvre plans.
* **Navigation**: estimates the current state (position, velocity, attitude, angular rates) from sensors.
* **Control**: generates forces and torques (via actuators) to track guidance commands using the navigation estimate.

#### Why GNC is critical

* Maintains correct **attitude** for power (solar array pointing), comms (antenna pointing), and payload ops.
* Preserves **orbital safety** and enables docking, reboosts, and station-keeping.
* Provides **disturbance rejection** (e.g., gravity-gradient, aerodynamic drag torques).
* Ensures **crew and payload** comfort by limiting jitter and transient loads.

#### Core responsibilities (at a glance)

* **Attitude**: determine and control orientation (quaternions, angular rates).
* **Orbit**: propagate and (optionally) plan manoeuvres in an orbital frame (e.g., ECI/LVLH).
* **Actuation**: allocate commands to CMGs, thrusters (and later magnetorquers).
* **Fault handling**: detect saturation/faults (e.g., CMG momentum build-up) and recover (e.g., unloading with thrusters).

#### Typical interfaces

* **Sensors**: IMU (rates), star tracker (attitude), GPS (position/velocity).
* **Actuators**: CMGs (continuous torque), thrusters (impulsive/continuous), magnetorquers (future).
* **Buses/other subsystems**: EPS (power limits), Comms (telemetry), OBC/Flight Software (commands & modes), GUI (viz + ops).

#### In Space Station OS (SSOS)

* **Navigation**: sensor inputs → estimated pose/rates for downstream control.
* **Control**: PD attitude control with **CMG mode** and **thruster mode**, plus **CMG unloading** when momentum saturates.
* **Dynamics**: rigid-body attitude dynamics and ECI translational propagation for orbit visualisation/analysis.



<html><head></head><body>
<hr>
<h2>2. GNC Architecture &amp; Components</h2>
<h3>2.1 System Overview</h3>
<p>The GNC subsystem inside <strong>Space Station OS</strong> is organised into modular ROS 2 nodes, each with a clear role in the estimation–control loop.<br>
The diagram below summarises data flow among the core elements.</p>
<pre><code class="language-mermaid">graph TD
    A[IMU / Star Tracker / GPS] --&gt; B[Sensor Interface]
    B --&gt; C[State Estimator&lt;br/&gt;(sense_estimate.cpp)]
    C --&gt; D[Orbit Dynamics&lt;br/&gt;(orbit_dynamics.cpp)]
    D --&gt; E[Control Torque&lt;br/&gt;(control_torque.cpp)]
    E --&gt; F[Thruster Matrix&lt;br/&gt;(thruster_matrix.cpp)]
    F --&gt; G[Physics Motion&lt;br/&gt;(physics_motion.cpp)]
    G --&gt; H[Torque Collector / CMG Interface]
    E --&gt; I[EPS / Comms / GUI Visualization]
    H --&gt; I
    D --&gt; I
</code></pre>
<p><strong>Data Flow Summary</strong></p>
<ol>
<li>
<p><strong>Sensors</strong> generate raw inertial, attitude, and position data.</p>
</li>
<li>
<p><strong>Estimator</strong> fuses sensor inputs to obtain orientation (quaternion) and angular rates.</p>
</li>
<li>
<p><strong>Orbit Dynamics</strong> integrates the spacecraft’s translational motion in the Earth-Centered Inertial (ECI) frame.</p>
</li>
<li>
<p><strong>Controller</strong> computes required body-frame torques to track desired attitude or orbital states.</p>
</li>
<li>
<p><strong>Thruster Matrix</strong> converts those torques into actuator-level commands using the spacecraft geometry.</p>
</li>
<li>
<p><strong>Physics Motion</strong> updates rotational dynamics and publishes physical states for visualization and feedback.</p>
</li>
<li>
<p><strong>Torque Collector</strong> forwards CMG/Thruster commands to the EPS and logs telemetry for diagnostics.</p>
</li>
</ol>
<hr>
<h3>2.2 Core Software Modules</h3>

Module | Purpose
-- | --
sense_estimate.cpp | Sensor-fusion node combining IMU, star-tracker, and GPS to publish estimated pose and angular velocity.
orbit_dynamics.cpp | Propagates orbital motion using Runge–Kutta 4 (RK4) integration of two-body dynamics in the ECI frame.
physics_motion.cpp | Simulates rigid-body attitude motion via Euler’s equations and quaternion kinematics; includes gravity-gradient torque.
control_torque.cpp | Computes control torques using a PD law; supports CMG and thruster modes with automatic momentum unloading.
thruster_matrix.cpp | Maps commanded torques to individual thruster forces using URDF geometry and pseudoinverse allocation.
torque_collector.cpp | Aggregates CMG and thruster outputs for routing to EPS and telemetry logging.
physics_sensor.cpp | Produces simulated IMU, gyro, and star-tracker signals for testing and visualization.


<p><strong>Inter-Subsystem Links</strong></p>
<ul>
<li>
<p><strong>EPS:</strong> supplies power limits and receives actuator demand</p>
</li>
<li>
<p><strong>Thermal Control:</strong> can use torque or attitude data for radiator pointing</p>
</li>
<li>
<p><strong>Comms:</strong> uses attitude data for antenna alignment</p>
</li>
<li>
<p><strong>GUI Visualizer:</strong> subscribes to <code>/gnc/pose_est</code>, <code>/gnc/orbit_path</code> for live display</p>
</li>
</ul>
<hr>
<p></body></html>


## 3. Theory & Algorithms

This section provides a conceptual overview of the key principles that the GNC subsystem in **Space Station OS** is built upon.
Detailed equations, derivations, and control proofs are available in the `research/` folder of the package, as well as in the linked NASA NESC Academy tutorial.

---

### 3.1 Reference Frames and Coordinate Systems

The GNC subsystem uses several coordinate systems to describe the motion and orientation of the space station:

* **Earth-Centered Inertial (ECI)** – A fixed reference frame used for orbital propagation.
* **Earth-Centered Earth-Fixed (ECEF)** – Rotates with the Earth; used for surface-based tracking.
* **Local Vertical Local Horizontal (LVLH)** – The local orbital frame aligned with the station’s current orbit; used for attitude control.
* **Body Frame** – Attached to the spacecraft’s structure; used for sensor and actuator alignment.

Transformations between these frames are handled internally by quaternion or rotation-matrix operations so that every module can interpret physical quantities consistently.

---

### 3.2 Attitude Determination

Attitude determination means figuring out how the spacecraft is oriented in space.
The **sense_estimate** node combines data from the IMU (which measures angular rates), the star tracker (which provides absolute orientation), and the GPS (which gives orbital position).
By fusing these inputs, the system obtains a stable estimate of the vehicle’s orientation and angular velocity.

For advanced missions, this process can use algorithms like QUEST or an Extended Kalman Filter (EKF) to improve robustness, but the current implementation focuses on a lightweight fusion approach suitable for real-time simulation.

---

### 3.3 Attitude Control

Attitude control keeps the spacecraft pointing in the correct direction.
The **control_torque** node implements a Proportional-Derivative (PD) controller that calculates how much torque is required to reduce pointing errors and stabilize the vehicle.

The control system supports two operating modes:

* **CMG Mode:** Uses Control Moment Gyros for fine, continuous torque control.
* **Thruster Mode:** Converts torque commands into small thruster firings when CMGs are saturated or unavailable.

Controller gains are set through ROS 2 parameters, allowing the behavior to be tuned for different mission profiles.

---

### 3.4 Orbit Determination and Prediction

The **orbit_dynamics** node simulates the spacecraft’s translational motion around Earth.

### 3.5 Orbital Manoeuvring and Trajectory Planning

This part of GNC plans and executes orbit changes or station-keeping manoeuvres.
The **thruster_matrix** and **torque_collector** nodes distribute control commands across the available actuators based on spacecraft geometry.
While the current system performs basic reboost and attitude-hold tasks, the framework is ready for advanced features such as:

* Optimal thrust allocation
* Autonomous collision-avoidance logic
* Energy-efficient trajectory planning

---

### 3.6 Supporting Concepts

Several mathematical and physical ideas underpin the GNC subsystem:

* Quaternions and rotation matrices for representing attitude
* Rigid-body dynamics and conservation of angular momentum
* Linear feedback control theory for stability and damping
* Numerical integration for propagating orbital states

For readers who want a deeper theoretical understanding, see the `research/` folder inside the ``space_station_gnc`` package and the following tutorial:

👉 **[[NASA NESC Academy – Spacecraft Attitude Control Fundamentals](https://nescacademy.nasa.gov/video/a7a5f8a39011410a86c1124231358ab31d)](https://nescacademy.nasa.gov/video/a7a5f8a39011410a86c1124231358ab31d)**

---

## 5. How to Run the GNC Simulation

The **GNC subsystem** in Space Station OS is designed to be modular.
Different launch files are provided for running the core nodes, orbital propagation, and visualization independently or together.
All launch files are located in the `launch/` directory of the `space_station_gnc` package.

---

### 5.1 Core Simulation

To start the main GNC loop (sensor fusion, control torque, thruster matrix, and physics modules):

```bash
ros2 launch space_station_gnc gnc_core.launch.py
```

This command launches:

* **sense_estimate** – sensor fusion and attitude estimation
* **control_torque** – attitude control and CMG/thruster command generation
* **thruster_matrix** – actuator command distribution
* **physics_motion** – rigid-body rotational dynamics
* **physics_sensor** – simulated IMU and star tracker outputs
* **torque_collector** – aggregation of CMG and thruster data for EPS

These nodes continuously exchange messages through ROS 2 topics such as `/gnc/pose_est`, `/gnc/angvel_est`, `/gnc/cmg_torque_cmd`, and `/gnc/thruster_cmd`.

---

### 5.2 Orbital Propagation

The **orbit_dynamics** node runs separately because it performs higher-level orbital propagation and can be enabled when needed for visualization or trajectory analysis.

```bash
ros2 launch space_station_gnc orbit_dynamics.launch.py
```

This node publishes orbital position and velocity on:

* `/gnc/orbit_path`
* `/gnc/position_est`
* `/gnc/velocity_est`

---

### 5.3 Visualization in RViz

To visualize the spacecraft and telemetry data in RViz, use:

```bash
ros2 launch space_station_gnc gnc_rviz.launch.py
```

This launch file:

* Loads the **ISS URDF model**
* Opens RViz with preconfigured displays for attitude, orbit path, and actuator vectors
* Subscribes to GNC topics published by `gnc_core.launch.py` or `orbit_dynamics.launch.py`

You can observe real-time spacecraft orientation, torque vectors, and thruster activity in the 3D view.

---

### 5.4 Typical Workflow

1. **Start Core Simulation**

   ```bash
   ros2 launch space_station_gnc gnc_core.launch.py
   ```

2. **(Optional)** Start Orbit Dynamics in a new terminal:

   ```bash
   ros2 launch space_station_gnc orbit_dynamics.launch.py
   ```

3. **Visualize** in RViz:

   ```bash
   ros2 launch space_station_gnc gnc_rviz.launch.py
   ```

4. Adjust parameters dynamically using:

   ```bash
   ros2 param set /control_torque kp_cmg 1.5
   ros2 param set /control_torque kd_cmg 0.9
   ```

5. Stop all nodes with `Ctrl + C`.

---

### 5.5 Important Notes

* Ensure `ros2 launch` commands are executed from a sourced workspace (`source install/setup.bash`).
* The GNC simulation is independent of the orbit dynamics node; this allows faster iteration when testing control algorithms.
* The RViz session is optional but recommended for debugging attitude or actuator behavior.
* The GNC nodes publish diagnostic and telemetry messages that can also be monitored using `rqt_graph` or `rqt_plot`.

---

## 6. References and Further Reading

* **Wertz, J. R.** *Spacecraft Attitude Determination and Control.* Springer, 1978.
* **Curtis, H. D.** *Orbital Mechanics for Engineering Students.* Elsevier, 2021.
* **NASA JSC.** *ISS GNC Overview Manual,* 2020.
* **NASA NESC Academy:** [[Spacecraft Attitude Control Fundamentals](https://nescacademy.nasa.gov/video/a7a5f8a39011410a86c1124231358ab31d)](https://nescacademy.nasa.gov/video/a7a5f8a39011410a86c1124231358ab31d)
* **NASA GNC State-of-Art documentation:**  https://www.nasa.gov/smallsat-institute/sst-soa/guidance-navigation-and-control/
* Internal documentation: see the `research/` folder in this package for derivations, control design notes, and verification results.

---





