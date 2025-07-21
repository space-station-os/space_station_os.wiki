_Last updated: 2025-07-20_

This page outlines the various use cases of the Space Station OS (SSOS) project.  
It covers both high-level operational use cases and specific user interaction modes.

---

## 1. System-Level Operational Use Cases

*Based on the SSOS System Requirement Specification (SRS) Document - SSOS-2025003NC*

### 1.1 Development of Space Station Utilizing Integrated SSOS

- SS developers use SSOS to integrate and simulate various subsystems (e.g., GNC, ECLSS).
- Fault scenarios can be injected to verify FDIR (Fault Detection, Isolation, and Recovery) mechanisms.
- SS subsystem engineers test their hardware interfaces with SSOS in loop.
- Visiting vehicle developers refer to SSOS-defined interface specifications.
- Simulations include fuel mass change, center of mass shift, and inter-subsystem interaction.

### 1.2 Operation of Space Station Utilizing Integrated SSOS

- SSOS is deployed during actual flight operation and provides GUI interfaces.
- SS operation directors use SSOS to design operational timelines and validate them via simulation.
- Ground operators use SSOS ground station interface to monitor and send commands.
- Visitors (astronauts) interact with SSOS systems, respond to malfunctions.

### 1.3 Accepting a Visiting Vehicle to the Space Station

- Visiting vehicle developers acquire interface control specifications from SSOS.
- Fuel mass changes and docking interface behavior can be simulated and tested.

---

## 2. User Interaction Modes (e.g., ECLSS GUI Demo)

*As described in [Pull Request #85](https://github.com/space-station-os/space_station_os/pull/85)*

This section focuses on user-side interaction scenarios based on GUI applications for demo or testing purposes.  
Currently, ECLSS demos support the following user modes:

### 2.1 Single Mode User

- **Role**: Ground station or simple user
- **Features**:
  - Predefined crew parameters
  - Simple interface
- **Purpose**: Basic scenario simulation

### 2.2 Developer

- **Role**: Academic researcher, advanced developer
- **Features**:
  - Full access to all subsystem parameters
  - Useful for deep subsystem validation
- **Purpose**: Evaluation, development, and verification

### 2.3 Astronaut Mode

- **Role**: Space station crew simulator
- **Features**:
  - Realistic control panel
  - Limited access to control for operational realism
  - Fault diagnosis (FDIR) support planned
- **Purpose**: Simulation of astronaut reaction to anomalies

---

## 3. Future Extensions (TBD)

- More operational and interaction use cases will be added as the SSOS evolves.
- We plan to cover user personas for:
  - Communication system testers
  - Thermal control validation
  - Power budget planners
  - Ground station autonomous operators

---
