# Home

Welcome to the **Space Station OS (SSOS)** Wiki — your starting point for understanding, simulating, and contributing to our open-source platform for intelligent space station operations.

SSOS treats the space station as both a smart habitat and a robotic system. It unifies the development, simulation, and real-time control of subsystems such as life support, guidance and navigation, power, thermal control, communication, and ground operations.

Visit our official website for a detailed overview: [https://spacestationos.com](https://spacestationos.com)

---

## 1. About Space Station OS

**Space Station OS (SSOS)** is a modular ROS 2-based platform for space systems simulation and autonomy. It enables:

- Real-time, integrated subsystem simulation
- Modular development with clear ROS 2 interfaces
- Autonomous and fault-tolerant control behaviour
- Seamless simulation-to-flight architecture
- Built-in FDIR (Fault Detection, Isolation, and Recovery)

Learn more about the mission and design philosophy at [spacestationos.com](https://spacestationos.com).

---

## 2. Getting Started

If you're new, follow the [Getting Started Guide](https://github.com/space-station-os/space_station_os/blob/feature/83-eclss/README.md) to:

- Install ROS 2 Humble and required dependencies
- Build the workspace using `colcon`
- Launch your first simulation using `HumanSimGui`
- Understand the structure of the system and subsystems

---

## 3. Integrated Subsystems

SSOS includes the following core subsystems, each documented in its own section:

### **[Technical Overview](#)**  
A high-level summary of all core subsystems and how they interact inside SSOS.

### **[GNC (Guidance, Navigation & Control)](#)**  
- Overview of GNC control logic and orientation algorithms  
- Topics and services used for control and feedback  
- Use case and sample simulation launch

### **[EPS (Electrical Power System)](#)**  
- Description of power flow, solar input, and load balancing  
- ROS 2 topics/services for monitoring and switching  
- Example scenarios and testable demos

### **[ECLSS (Environmental Control & Life Support)](#)**  
- Air revitalization, water recovery, and oxygen generation  
- Subsystem actions, services, and crew modeling  
- GUI demo using `HumanSimGui`

### **[Ground Station](#)**  
- Explanation of mission control integration  
- How SSOS interfaces with ground ops  
- How to run and use the Ground Station GUI

---

## 4. How to Contribute

We welcome contributions! Please read our [Contribution Guide](https://github.com/space-station-os/space_station_os/blob/feature/83-eclss/docs/CONTRIBUTING.md) for:

- Branch naming and PR workflow  
- Code quality and documentation rules  
- Guidelines for submitting issues or feature requests

---

> Ready to dive in? Head to [Getting Started](https://github.com/space-station-os/space_station_os/blob/main/README.md) or explore the [Integrated Subsystems](#) section to begin.

***
