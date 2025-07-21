_Last updated: 2025-07-20_

This page outlines the various use cases of the Space Station OS (SSOS) project.  
It covers both high-level operational use cases and subsystem-specific user interaction modes.

---

## 1. System-Level Operational Use Cases

*Adapted from the System Requirement Specification (SSOS-2025003NC)*

### 1.1 Development of Space Station Utilizing Integrated SSOS

1.1.1 SS developers integrate subsystems using Integrated SSOS.  
1.1.2 SS developers simulate station-wide behaviors including fuel mass change and center-of-mass shifts.  
1.1.3 SS developers test Fault Detection, Isolation, and Recovery (FDIR) by injecting fault scenarios.  
1.1.4 SS subsystem engineers test hardware-in-the-loop configurations with simulated SSOS interfaces.  
1.1.5 Visiting vehicle developers use SSOS-defined interface specifications.  
1.1.6 Engineers validate control configurations using SSOS-provided models and runtime execution.

### 1.2 Operation of Space Station Utilizing Integrated SSOS

1.2.1 SS operation directors design and validate flight timelines via SSOS simulation.  
1.2.2 Ground operators monitor system states and issue commands using SSOS ground interfaces.  
1.2.3 Ground operators handle fault notifications and initiate operational responses.  
1.2.4 Onboard visitors (astronauts) interact with SSOS-based interfaces and handle in-flight anomalies.

### 1.3 Accepting a Visiting Vehicle

1.3.1 Visiting vehicle developers refer to Integrated SSOS to obtain and test interface control specifications.  
1.3.2 Joint simulation of docking dynamics and fuel transfer scenarios is supported via SSOS.

---

## 2. Subsystem-Specific Interaction Use Cases

This section describes how specific subsystems of SSOS support different user interaction modes.  
Each subsystem includes modes for ground users, researchers, and astronauts.  
The format will be extended to all subsystems; currently only ECLSS is fully defined.

---

### 2.1 Environmental Control and Life Support System (ECLSS)

#### 2.1.1 Overview

The ECLSS GUI demo supports three modes of user interaction:

##### 2.1.1.1 Single Mode User
- Role: Ground station operator or general user
- Interface: Simplified GUI with crew parameters
- Purpose: Quick scenario setup and evaluation

##### 2.1.1.2 Developer
- Role: Academic or subsystem developer
- Interface: Full access to ECLSS control parameters and internal states
- Purpose: Deep system simulation, control testing, model validation

##### 2.1.1.3 Astronaut Mode
- Role: Onboard user (astronaut)
- Interface: Limited control panel mimicking operational constraints
- Purpose: Training for in-situ anomaly handling
- Note: Fault diagnosis (FDIR) functionality under development

---

### 2.2 Guidance, Navigation and Control (GNC)

#### 2.2.1 Overview

The Guidance, Navigation and Control (GNC) subsystem of SSOS provides the foundational simulation and control logic for managing spacecraft attitude and orbital behavior.  
Its primary role is to support integrated system testing, operator visualization, and control algorithm validation using a simplified but extensible architecture.

Rather than replicating flight-certified GNC stacks, SSOS focuses on modular, interpretable components suitable for:

- Testing actuator and dynamics loop integration (e.g., thrusters, reaction wheels)
- Validating control laws (e.g., PID, quaternion feedback)
- Simulating rigid body dynamics and orbital motion
- Enabling interaction with other subsystems (e.g., thermal, power) based on estimated position and attitude

SSOS GNC currently supports:

- 6-DOF rigid body simulation
- Thruster-based actuation
- PID-based attitude controllers
- GNC Sensor modeling
- Orbital mechanics integration (under development)
- Rendezvous and Docking from/to another visiting vehicle (TODO)

In future versions, orbital estimation (e.g., sun vector, Earth horizon, eclipse prediction) will become a key output of the GNC system, supporting downstream systems such as:

- Solar power scheduling
- Thermal load estimation
- Communication link prediction

#### 2.2.2 Interaction Modes

##### 2.2.2.1 Single Mode User
1. **Role**: Educator or demo participant  
2. **Interface**: Simple launch presets for attitude or orbit demo  
3. **Purpose**: Observe basic attitude maneuvers (e.g., roll, yaw) using pre-defined thrust sequences  
4. **Example**: Execute a rotation maneuver with constant mass and inertia

---

##### 2.2.2.2 Developer

The Developer mode supports two complementary user roles:  
- **Software-side developers** who design control laws and system logic  
- **Hardware-side developers** who implement real-world devices that conform to SSOS software interfaces

---

###### 2.2.2.2.1 GNC Engineer / Researcher

1. **Role**: GNC engineer, simulation developer, or academic researcher  
2. **Interface**:
   - Define thruster matrices and actuator configurations  
   - Implement custom control laws (e.g., PID, quaternion feedback)  
   - Load spacecraft physical parameters from URDF (mass, CoG, inertia)  
   - Simulate external disturbances or sensor bias/noise

3. **Purpose**:
   - Validate the robustness and performance of attitude/orbit control logic  
   - Explore different spacecraft configurations or mission profiles  
   - Test system behavior in nominal and off-nominal conditions

4. **Example**:
   - Compare control responses under different inertia settings  
   - Tune controller gain to achieve minimum time rotation  
   - Simulate sun-pointing logic and validate under orbital light conditions

---

###### 2.2.2.2.2 Future Hardware Supplier

1. **Role**: Sensor or actuator vendor aiming to integrate real-world hardware into SSOS-compatible systems  
2. **Interface**:
   - Emulate or model hardware behavior within SSOS (e.g., IMU, star tracker, thruster driver)  
   - Conform to ROS 2 message and service definitions as specified by SSOS  
   - Test hardware-in-the-loop integration using the digital twin environment

3. **Purpose**:
   - Ensure software compatibility before physical integration  
   - Support simulation-driven development (SDD) and modular spacecraft architecture  
   - Participate in a standardized development process aligned with community-driven SSOS standards

4. **Example**:
   - Simulate the output of a commercial-grade star tracker using SSOS sensor interface  
   - Prototype a cold-gas thruster that responds to `geometry_msgs/Twist` or `sensor_msgs/Imu` inputs  
   - Validate heat dissipation or reaction delays under software-defined constraints

---

##### 2.2.2.3 Astronaut Mode
1. **Role**: Crew-side behavior simulation (planned)  
2. **Interface**: Visual indicator of spacecraft orientation, fault notifications  
3. **Purpose**: Understand how control system status is conveyed to astronauts  
4. **Note**: May include anomaly injection and simplified manual override simulation in later versions

---

##### 2.2.2.4 Operator Mode
1. **Role**: Ground Station operator managing spacecraft orientation and orbit  
2. **Interface**:
   - Ground Station dashboard for monitoring attitude, angular velocity, orbital parameters  
   - Command interface for initiating maneuvers or switching control modes  
   - Optional access to estimated vectors (e.g., sun direction, nadir, velocity vector)  
3. **Purpose**:
   - Confirm spacecraft maintains correct attitude during operations (e.g., sun tracking, docking)
   - Prepare and upload timeline-based maneuvers
   - Monitor stability, identify anomalies (e.g., divergence from control target)
4. **Example**:
   - Operator verifies that solar array is sun-pointing before battery discharge
   - Ground control prepares ISS-like reboost using multiple burns and verifies trajectory deviation

---

#### 2.2.3 Development Philosophy

SSOS GNC prioritizes transparency, modularity, and system-level integration.  
While not aiming for high-fidelity physics simulation initially, it provides a robust base for:

- Connecting guidance laws with realistic actuation models  
- Supporting fault-tolerant behavior through fault injection or sensor emulation  
- Providing attitude and orbit context for other subsystems (thermal, power, comms)

The architecture is designed for gradual extension. Future developments may include:

- Orbital propagators and perturbation models  
- Sensor simulation (IMU, sun sensors, GNSS, star trackers)  
- Eclipse prediction and sun visibility estimation  
- Coupling with FDIR and mission timeline simulation







#### 2.2.1 Interaction Modes
- **TODO**: Define GNC user interaction roles and control levels

---

### 2.3 Electrical Power System (EPS)

#### 2.3.1 Interaction Modes
- **TODO**: Define EPS simulation and user operation patterns

---

### 2.4 Thermal Control System

#### 2.4.1 Overview

The Thermal Control System (TCS) component in SSOS adopts a simplified modeling approach in its initial implementation.  
Rather than running high-fidelity simulations for each device, the goal is to demonstrate system-level correctness by solving a lightweight thermal network model.

This model solves a set of differential equations over a reduced-node network representing modules or surfaces.  
Users can define this thermal network with simplified topology, which still captures essential behaviors of heat flow and accumulation.

The SSOS TCS provides:
- An interface for defining modular thermal models (e.g., via YAML or launch configuration)
- A basic thermal solver that integrates the network over time
- Visualization support in RViz or other plotting tools

TCS plays a dual role:
- In development and simulation: verifying component behavior and integration
- In operations: enabling real-time status awareness and fault prevention

#### 2.4.2 Interaction Modes

##### 2.4.2.1 Single Mode User
1. **Role**: General user or educator  
2. **Interface**: Minimal configuration with pre-defined simplified model  
3. **Purpose**: Visualize heat propagation between modules using basic network  
4. **Example**: See temperature drift over time in isolated or sun-exposed modules

---

##### 2.4.2.2 Developer
1. **Role**: Researcher or system integrator  
2. **Interface**:
   - Customizable thermal topology
   - Definition of thermal nodes, conductances, solar input, etc.
   - Integration with other subsystem parameters (e.g., power system)
3. **Purpose**: Evaluate how thermal design choices affect system behavior  
4. **Example**: Tune radiator parameters or compare different thermal control strategies

---

##### 2.4.2.3 Astronaut Mode
1. **Role**: Crew-side interaction (future)  
2. **Interface**: Simplified display panel showing alerts or safe/unsafe states  
3. **Purpose**: Notify astronauts of thermal anomalies or overheating risks  
4. **Note**: Advanced thermal override or fault mitigation not planned in early versions

---

##### 2.4.2.4 Operator Mode
1. **Role**: Ground-based operations team (via Ground Station interface)  
2. **Interface**:
   - Thermal maps and time-series graphs displayed on Ground Station dashboard  
   - Adjustable threshold parameters and control settings via config or GUI  
3. **Purpose**:
   - Monitor real-time thermal state of each module  
   - Detect abnormalities early (e.g., rising temperatures near battery or crew areas)  
   - Set initial operating conditions before launch or maneuver  
4. **Example**:
   - Operator configures day/night cycle profiles and observes deviation from expected thermal trends  
   - TCS triggers alert when radiator fails to respond in orbit

---

#### 2.4.3 Development Philosophy

The TCS in SSOS is not intended as a full-featured thermal analysis tool, but rather as a platform to:

- Enable integrated thermal reasoning at the system level  
- Support visualization and component-level behavior validation  
- Provide an extensible basis for future refinement

Initial use cases intentionally avoid detailed fluid modeling or computationally heavy simulations.  
As SSOS evolves, we aim to support:

- Optional refinement of thermal node networks  
- Toggle between lightweight operational mode and analysis mode  
- Coupling with future ECLSS and FDIR modules


---

### 2.5 Communication System

#### 2.5.1 Interaction Modes
- **TODO**: Define communication testing interface and user categories

---

### 2.6 Ground Station Operations

#### 2.6.1 Interaction Modes
- **TODO**: Summarize ground station interfaces and operation roles

---

## 3. Future Extensions

3.1 This section will be updated as more subsystems are integrated into the GUI and simulation loop.  
3.2 Additional modes (e.g. AI-based planning, autonomy testing) are under discussion.

---