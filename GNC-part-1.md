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


