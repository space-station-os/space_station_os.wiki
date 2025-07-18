# Environmental Control and Life Support Systems (ECLSS)

Environmental Control and Life Support Systems (ECLSS) are essential for sustaining human life in space by providing a controlled environment that includes air revitalization, water recovery, and waste management. This document serves as an overview of ECLSS and provides links to specific subsystems implemented as part of this project.

---

## Overview of ECLSS Subsystems

ECLSS consists of multiple interconnected subsystems to maintain habitable conditions for astronauts:

- **Air Revitalization System (ARS):** Handles CO₂ removal, moisture control, and contaminant filtration to maintain breathable air.
- **Oxygen Recovery System (ORS):** Converts water into oxygen through electrolysis and uses hydrogen recovery to form a closed-loop system.
- **Water Recovery and Balance Systems:** Processes crew urine, atmospheric condensation, and Sabatier-produced water for reuse.
- **Temperature and Humidity Control:** Regulates cabin conditions to ensure thermal comfort and moisture control.

---

## Available Subsystem Implementations

Below are the specific subsystems implemented as part of this project. Click a link to jump to the section:

1. [Air Revitalization System (ARS)](#Air Revitalisation System (ARS))
2. [Oxygen Recovery System (ORS)](#Oxygen Generation System (OGS))
3. [Water Recovery and Purification Systems (WRPS)](#Water Recovery System (WRS))

---

# Air Revitalisation System (ARS)

## Real-World Context: CDRA on the ISS

Onboard the International Space Station (ISS), the **Carbon Dioxide Removal Assembly (CDRA)** is responsible for maintaining safe atmospheric conditions by removing CO₂ and humidity from cabin air. It uses a **4-bed molecular sieve system** with alternating desiccant and adsorbent beds operating in pressure swing cycles. SSOS simulates this functionality in software, modeling the dynamic behavior of CDRA within a ROS 2 architecture.

---

## Overview

The **Air Revitalisation System (ARS)** is a ROS 2 action-based simulation node that models CO₂ and humidity scrubbing in a closed-loop space habitat. It simulates the CDRA (Carbon Dioxide Removal Assembly) found in the ISS, with key features like adsorbent/desiccant bed temperature monitoring, contaminant management, CO₂ storage regulation, and failure diagnostics.



## Functional Description

The `ars` provides the `air_revitalisation` action server, which processes incoming goals for removing CO₂, moisture, and contaminants from cabin air.

### Core Features

- **ROS 2 Action Server (`air_revitalisation`)**  
  Handles revitalisation simulation cycles with real-time feedback and final status:
  - Cabin CO₂ level  
  - Venting amounts  
  - Bed activity status (Desiccant & Adsorbent)

- **CO₂ Storage Monitoring**  
  Publishes `/co2_storage` (`std_msgs/msg/Float64`) to reflect cumulative stored CO₂.

- **Diagnostics and Failure Injection**
  - Publishes `/ars/heartbeat` (`diagnostic_msgs/msg/DiagnosticStatus`)
  - Injects probabilistic failures (e.g. contaminant spikes, overheat warnings)

- **Contaminant Management**  
  Simulates gradual ambient contamination and triggers warnings when limits are breached.

- **CO₂ Service Interface**  
  Implements `/ars/request_co2` (`Co2Request` service) to allow other systems to request stored CO₂.

---

## Data Flow Summary

```text
Cabin Input → Desiccant Bed 1 → Adsorbent Bed 1 → Adsorbent Bed 2 → CO₂ Storage
                                  ↓
                      Desiccant Bed 2 (adds humidity)
```

🔗 [Read the full SSOS ARS implementation](space_station_eclss/src/ars_systems/README.md)

# Oxygen Generation System (OGS)

## Real-World Context: OGS on the ISS

The **Oxygen Generation System (OGS)** aboard the ISS is part of NASA’s life support infrastructure. It uses **electrolysis** to split water into **oxygen (O₂)** and **hydrogen (H₂)**. While oxygen is released into the cabin, hydrogen is either vented or sent to a **Sabatier reactor**. There, it reacts with carbon dioxide (from ARS) to form methane (CH₄, vented) and water (recycled), closing the oxygen loop and conserving valuable resources.

SSOS simulates this closed-loop behavior — integrating OGS with ARS and WRS subsystems, and modeling process reliability, flow logic, and diagnostics.

---

## Overview

The **Oxygen Generation System (OGS)** is a ROS 2-based simulation node that models key oxygen recovery processes including:

- **Water electrolysis**  
- **Hydrogen handling and Sabatier reaction**  
- **Grey water routing to WRS**  
- **System diagnostics and failure modes**

This action-based architecture supports dynamic simulation goals, fault injection, and real-time telemetry for downstream integration.

---

## Functional Description

The `ogs_system` node exposes the `oxygen_generation` action server. It processes requests to produce oxygen from water, while managing byproducts like hydrogen and methane and coordinating with the ARS and WRS subsystems.

### Key Features

- **ROS 2 Action Server (`oxygen_generation`)**  
  Accepts oxygen generation goals and simulates full electrolysis + Sabatier chain

- **Integrated Service Clients**  
  - Requests water from `/wrs/product_water_request`  
  - Pulls CO₂ from `/ars/request_co2`  
  - Sends grey water via `/grey_water`  
  - Responds to oxygen requests on `/ogs/request_o2`

- **Diagnostics Publisher**  
  Publishes system-wide status on `/ogs/diagnostics`

- **Failure Injection**  
  Simulates electrolysis or reactor faults via `enable_failure` and safety parameter thresholds

---

## System Flow Diagram

```text
      +----------------+
      | Product Water  |
      |   Request      |
      +-------+--------+
              |
              v
      +--------------------+
      |   Electrolysis     |
      | Generates O₂, H₂   |
      +--------+-----------+
               |
     +---------+---------+
     |     Sabatier      |
     | CO₂ + H₂ → CH₄ + H₂O
     +----+-------+------+
          |       |
      CH₄ vent  Grey Water → WRS
```

🔗 [Read the full ORS documentation](space_station_eclss/src/ors_systems/README.md)

---
# Water Recovery System (WRS)

## Overview

The **Water Recovery System (WRS)** is a ROS 2 action-based simulation node that models the wastewater recycling process aboard a space station. Inspired by the **Urine Processor Assembly (UPA)** and **Water Processor Assembly (WPA)** on the ISS, it simulates multi-stage purification, diagnostics, failure handling, and integration with downstream systems like the **Oxygen Generation System (OGS)**.

---

## Functional Description

The `wrs_action_server` handles incoming goals for converting crew urine into purified product water. The system performs staged purification, temperature monitoring, and grey water recovery, and automatically forwards clean water to OGS for oxygen generation.

### Core Features

* **ROS 2 Action Server (`/water_recovery_systems`)**  
  Executes simulated purification cycles with asynchronous feedback and fault injection.

* **Product Water Interface**  
  Service-based interface (`/wrs/product_water_request`) allows OGS or external systems to draw water.

* **Grey Water Integration**  
  Receives grey water from OGS (`/grey_water`) and returns it to the purification cycle.

* **Diagnostics & Monitoring**  
  Publishes `/wrs/diagnostics` and `/wrs/product_water_reserve` for health and reserve levels.

---

## Parameters

| Parameter                    | Type     | Description                                     | Default  |
|-----------------------------|----------|-------------------------------------------------|----------|
| `enable_failure`             | `bool`   | Enable simulated failure checks                 | `true`   |
| `product_max_capacity`       | `double` | Max tank size before overflow failure (L)       | `2000`   |
| `product_min_capacity`       | `double` | Min reserve limit for serving product water (L) | `300`    |
| `upa_max_temperature`        | `double` | Overheat limit for urine processing (°C)        | `70.0`   |
| `filter_max_temperature`     | `double` | Overheat limit for filtration stage (°C)        | `60.0`   |
| `ionization_max_temperature` | `double` | Overheat limit for ionization bed (°C)          | `65.0`   |

---

## Data Flow Summary

```text
Urine Input
    ↓
Urine Processor → Filtration Unit → Ionization Bed
    ↓                         ↓
Product Water → Tank → Sent to OGS (automatically)
```

🔗 [Read the full WRS documentation](space_station_eclss/src/wrs_systems/README.md)

---

## **Execution Instructions**

### **1. Build the Workspace**

```bash
colcon build --packages-select space_station_eclss
source install/setup.bash
```

### **2. Launch Full ECLSS Simulation with GUI**

```bash
ros2 launch space_station_eclss eclss.launch.py
```

This will launch:

* The Human Simulation GUI
* ARS, WRS, and OGS system nodes
* All required ROS 2 interfaces for simulation

---

### REFERENCE
[NASA TECHNICAL STANDARDS FOR LIFE CRITICAL SYSTEMS](https://www.nasa.gov/wp-content/uploads/2023/07/eclss-technical-brief-ochmo.pdf)

<img width="592" height="370" alt="image" src="https://github.com/user-attachments/assets/e8e29b49-b282-4fe6-a20e-aaec5a99b861" />
