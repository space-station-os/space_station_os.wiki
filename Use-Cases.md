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

Detailed CFD or fine-mesh thermal analysis is intentionally excluded in the initial phase.  
Instead, the goal is to provide a testbed for:
- Component integration
- Parameter propagation
- Behavior visualization

More advanced thermal modeling (e.g., with refined node definitions or coupling to detailed ECLSS/FDIR behavior) may be introduced in later stages as the system matures.

#### 2.4.2 Interaction Modes

##### 2.4.2.1 Single Mode User
1. Role: General user or educator  
2. Interface: Minimal configuration with pre-defined simplified model  
3. Purpose: Visualize heat propagation between modules using basic network  
4. Example: See temperature drift over time in isolated or sun-exposed modules

##### 2.4.2.2 Developer
1. Role: Researcher or system integrator  
2. Interface: Customizable thermal topology  
   - Define nodes, thermal capacities, conductances, solar loads, etc.  
3. Purpose: Evaluate how topology and control affect system-wide temperature  
4. Example: Validate different radiator strategies under varying orbital lighting

##### 2.4.2.3 Astronaut Mode
1. Role: Crew-side simulation (planned)  
2. Interface: Operational-level information, thermal alarms only  
3. Purpose: Observe and respond to overheating events  
4. Note: In later stages, could include FDIR-like fault injections or isolation protocols, but not in initial scope

#### 2.4.3 Development Philosophy

The TCS in SSOS is not intended as a full-featured thermal analysis tool, but rather as a platform to:

- Enable integrated thermal reasoning at the system level
- Support visualization and component-level behavior validation
- Provide an extensible basis for future refinement

Initial use cases will avoid detailed fluid modeling or complex ECLSS interactions.  
Later developments may support:

- Selective enabling of refined thermal submodels
- Simplified mode for running with complex subsystems disabled (e.g., FDIR off)
- Use of SSOS as a lightweight thermal testbed for early-stage mission design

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