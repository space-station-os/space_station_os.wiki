# Thermal Control System

The **Thermal Control System (TCS)** in Space Station OS simulates how heat is managed aboard a spacecraft or space station. In space, maintaining temperatures within strict limits is critical, not just for electronics, but for crew survival. This page covers both the real-world principles (based on NASA's ISS ATCS) and how we simulate them in ROS 2.

---

## 1. Why Thermal Control Matters in Space

Unlike Earth, space has:

- No atmosphere to conduct or convect heat  
- Constant exposure to sunlight or deep-space cold  
- Rapid temperature fluctuations during orbit  

To keep equipment and humans safe, thermal energy must be:

- Collected from heat-generating systems  
- Transported efficiently  
- Rejected into space, often via radiators  

---

## 2. ISS-Inspired Architecture: ATCS

<img width="845" height="300" alt="image" src="https://github.com/user-attachments/assets/8af7398c-784f-4912-9ff1-676f1d681ac2" />

The **Active Thermal Control System (ATCS)** used in the ISS is the foundation for our simulation. It is split into:

### • Internal Active Thermal Control System (IATCS)

- Uses **water** as coolant inside modules  
- Circulates through coldplates and heat exchangers  
- Segregated into Low Temp Loop (LTL) and Moderate Temp Loop (MTL)  

### • External Active Thermal Control System (EATCS)

- Uses **anhydrous ammonia** as external coolant  
- Transfers heat from interface exchangers to rotating radiators  
- Capable of rejecting up to 70 kW of waste heat  

### • Photovoltaic Thermal Control System (PVTCS)

- Dedicated to power systems (e.g. solar array electronics)  
- Uses coldplates and radiators on P4, P6, S4, S6 segments  

### • Early External ATCS (EEATCS)

- Temporary cooling system used before EATCS was assembled  
- Consists of ammonia loops with fixed radiators  

---

## 3. Key Hardware Components

| Component         | Role                                                   |
|------------------|--------------------------------------------------------|
| **Pump Module (PM)** | Circulates ammonia, controls pressure and temp       |
| **Coldplates**       | Absorb heat from electronics (DDCU, MBSU)            |
| **Radiators**        | Reject heat via radiation to space                   |
| **IFHX**             | Transfers heat from water (IATCS) to ammonia (EATCS) |
| **PFCS**             | Controls fluid flow, temperature mixing              |
| **RBVM**             | Isolates/vents flow to/from radiator panels          |
| **TRRJ**             | Rotates radiators to optimise heat rejection         |
| **ATA & NTA**        | Ammonia and Nitrogen tanks (supply + pressure control) |

---

## 4. Simulation in Space Station OS

Our ROS 2–based simulation abstracts the above system into:

### • Thermal Nodes
Represent hardware components with:
- `temperature`
- `heat_capacity`
- `internal_power`

### • Thermal Links
Define how heat flows between nodes using:
- `conductance`
- `parent_link` → models directional flow

All nodes and links are defined in a configurable YAML file:

```yaml
- node_name: "MainComputer"
  parent_link: "base_link"
  heat_capacity: 950.0
  internal_power: 60.0
  conductance: 1.1
```

## 5. Heat Transfer Model

We use the **Runge-Kutta 4th Order (RK4)** numerical integration method to simulate heat propagation in the system. This provides higher accuracy and stability compared to simple Euler methods.

Each simulation step involves:

- **Internal power generation**  
  Each thermal node generates heat based on its `internal_power`.

- **Conduction-based heat flow**  
  Heat is exchanged between connected nodes through their thermal links, based on:  
  `Q = conductance × (T_neighbor - T_node)`

- **RK4 time integration**  
  Node temperatures are updated by applying the RK4 scheme to compute changes over time (`dt`), accounting for incoming/outgoing heat and heat capacity.

- **Cooling application**  
  If the system detects overheating (based on average node temperature), a cooling command is triggered, which gradually restores temperatures back to safe levels.

This results in smooth temperature evolution over time, resembling the real-time thermal dynamics of space station hardware.

---

## 6. Control Software & FDIR

The Thermal Control System (TCS) software controls and monitors system behavior. It performs actions such as:

- System startup  
- Loop reconfiguration  
- Valve positioning for flow and temperature control  

These operations can be automated or triggered via commands from ground stations or crew laptops.

Sensor telemetry (temperature, pressure, flow, quantity) is monitored and visualized by the software in real-time.  
In Space Station OS, this telemetry is published over ROS 2 topics like `/thermal/nodes/state` and `/thermal/links/flux`.

### Fault Detection, Isolation, and Recovery (FDIR)

FDIR logic ensures safety and reliability. It can:

- Detect overheating, overpressure, or flow issues  
- Publish diagnostic messages (`/thermals/diagnostics`)  
- Trigger recovery actions such as shutting off pumps or switching control loops  

FDIR can be enabled via:

```bash
ros2 param set /thermal_solver_node enable_failure true
```

## 7. Cooling Control & Failures

Cooling is activated when the average node temperature exceeds the `cooling_trigger_threshold`.

- Sends a heat value to the `/internal_loop_cooling` service  
- Simulates coolant absorbing excess heat  
- Gradually restores node temperatures toward their original state  
- If enabled, failures (like overheating) will publish to `/thermals/diagnostics`

You can enable simulated failure conditions using the ROS 2 parameter:

```bash
ros2 param set /thermal_solver_node enable_failure true
```

## 8. Verification and Analysis

The thermal simulation publishes real-time data through several ROS 2 topics:

- `/thermal/nodes/state` — publishes the temperature, power, and capacity of each node
- `/thermal/links/flux` — publishes heat flow between connected nodes
- `/thermals/diagnostics` — publishes diagnostic messages when failures or overheating are detected

## 9. Launching the Simulation

### Prerequisites

Before launching the thermal control simulation, ensure the following:

- ROS 2 Humble or Jazzy is installed
- The workspace is built with the `space_station_thermal_control` package
- A valid YAML configuration file (e.g. `thermal_nodes.yaml`) is available under `config/`

### Launch Command

To start the thermal control simulation:

```bash
ros2 launch space_station_thermal_control thermals.launch.py
```

## 10. Reference: ISS ATCS Design

The thermal simulation in Space Station OS is inspired by NASA’s **Active Thermal Control System (ATCS)** used aboard the International Space Station (ISS).

This real-world architecture provides the basis for modeling:

- Internal and external coolant loops using water and ammonia
- Interface Heat Exchangers (IFHX) for transferring heat between loops
- Rotating radiator panels for heat rejection to space
- Pump modules, accumulators, and fault recovery logic
- Coldplate-based heat collection from avionics and life support systems

The simulation captures not just heat transport, but also key behaviors like thermal thresholds, loop reconfiguration, and cooling fault recovery.

For detailed technical background, refer to:

**[ATCS overview](https://www.nasa.gov/wp-content/uploads/2021/02/473486main_iss_atcs_overview.pdf)**


