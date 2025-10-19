
# SSOS GNC Demo — Integration README 

## 1. Purpose

This demo provides a stable interface for a web dashboard to visualise and operate the SSOS GNC stack **on top of the existing topics**. It covers:

- Attitude state and actuator mode (CMG or Thruster)
- Thruster activity based on a selected thruster table    
- CMG state and torque commands    
- Time-series telemetry and command logs    
- (Optional) Ground track and illumination data    
- Incident-response path for **Nauka-like** manual thruster control    

Two binding options are supported:
- **Option A: Direct binding** to existing topics (no backend changes).    
- **Option B: Shim aggregator** that subscribes to existing topics and republishes a compact canonical message for the dashboard.
    
The interface is intentionally narrow and stable for early UI integration on **ROS 2 Humble**.

---

## 2. Repository Layout (proposed)

```
space_station_os/
├─ space_station_gnc/
│  ├─ launch/
│  │   └─ gnc_demo.launch.py
│  ├─ config/
│  │   ├─ thruster_tables/
│  │   │   ├─ nominal_table.yaml
│  │   │   └─ emergency_mode.yaml
│  │   └─ orbit_stub.yaml
│  ├─ src/
│  │   ├─ gnc_demo_node.cpp         # Shim aggregator (Option B), commands, logs
│  │   └─ orbit_stub_node.cpp       # (Optional) ground-track + sunlight stub
│  ├─ include/...
│  └─ CMakeLists.txt
└─ space_station_gnc_dashboard/      # Web UI project (Vue / OpenMCT), separate OK
```

---

## 3. Runtime Interfaces (topics, services, params)

### 3.1 Existing Topic Map (Option A: direct binding)

Below are the **existing topics** observed in the running system, grouped by the dashboard panels. The UI may subscribe/publish to these directly.

#### 3.1.1 Attitude & Rates (read)

- `/gnc/pose_est` — estimated pose (geometry_msgs/msg/Quaternion)    
- `/gnc/pose_ref` — reference pose (geometry_msgs/msg/Quaternion)
- `/gnc/attitude_LVLH` — attitude relative to LVLH (geometry_msgs/msg/Quaternion)    
- `/gnc/tlm/err_angle_deg` — attitude error [deg] (std_msgs/msg/Float64)    
- `/gnc/tlm/err_axis` — attitude error axis (geometry_msgs/msg/Vector3)    
- `/gnc/angvel_est` — angular velocity estimate (geometry_msgs/msg/Vector3)    
- `/gnc/angvel_body` — body angular rate (geometry_msgs/msg/Vector3)    
- `/gnc/tlm/omega_dps` — angular rate [deg/s] (geometry_msgs/msg/Vector3)
    
#### 3.1.2 Actuation Mode & Commands (read/write)

- `/gnc/mode_actuation` — current/commanded actuation mode; values typically `"cmg"` or `"thruster"` (`std_msgs/String`)    
- `/gnc/torque_cmg_cmd` — commanded CMG torque (geometry_msgs/msg/Vector3)    
- `/gnc/torque_thr_cmd` — commanded torque from thrusters (geometry_msgs/msg/Vector3)    
- `/gnc/tlm/tau_cmd` — commanded total torque telemetry (geometry_msgs/msg/Vector3)    
- `/gnc/tlm/tau_from_thr` — torque from thrusters only (geometry_msgs/msg/Vector3)
    

#### 3.1.3 Thrusters (read/write)
- `/gnc/thr_thruster_cmd` — thruster-level firing command (std_msgs/msg/Float32MultiArray)    
- `/gnc/thr_force_cmd` — total force command (std_msgs/msg/Float32MultiArray)    
- `/gnc/thr_duty_cmd` — PWM duty command (std_msgs/msg/Float32MultiArray)    
- `/gnc/tlm/force_norm` — norm of commanded/measured force (std_msgs/Float64)
    

#### 3.1.4 CMG State (read)
- `/gnc/cmg_h` — CMG wheel momentum vector (geometry_msgs/msg/Vector3)    
- `/gnc/cmg_del` — CMG gimbal angles or delta (std_msgs/msg/Float64MultiArray)    
- `/gnc/tlm/cmg_unload_active` — unloading active flag (std_msgs/msg/Bool)
    

#### 3.1.5 Sensors (read)
- `/gnc/imu_raw` — IMU raw data    (geometry_msgs/msg/Vector3)
- `/gnc/startracker_raw` — star tracker raw data    (geometry_msgs/msg/Quaternion)
- `/gnc/gps_raw` — GPS raw data    (geometry_msgs/msg/Vector3)
- `/gnc/position_est`, `/gnc/position_ECEF` — position estimates (geometry_msgs/msg/Vector3)    
- `/gnc/ang_acc` — angular acceleration (geometry_msgs/msg/Vector3)  
    

#### 3.1.6 Test/Overwrite & Simulation (write/read)
- `/gnc/attitude_overwrite` — overwrite attitude for testing (geometry_msgs/msg/Quaternion)    
- `/gnc/angvel_overwrite` — overwrite angular rate (geometry_msgs/msg/Vector3)    
- `/gnc/t_fwd_sim` — forward-simulation telemetry/control hook (std_msgs/msg/Float64)    

#### 3.1.7 Status & Inhibit Flags (read)
- `/gnc/tlm/inhibit_flags` — inhibit bits/flags (`std_msgs/UInt32` or custom)    

> The dashboard can build the four panels as follows:> 
> - **Attitude View** uses `/gnc/pose_est`, `/gnc/attitude_LVLH`, `/gnc/angvel_body`, `/gnc/tlm/err_angle_deg`, `/gnc/mode_actuation`, CMG and thruster activity indicators.>     
> - **Orbit Track View** uses the optional stub in §3.4 or the project’s own propagator.>     
> - **Actuation Control View** publishes to `/gnc/mode_actuation`, and for thrusters uses `/gnc/thr_thruster_cmd` or `/gnc/thr_duty_cmd` according to the existing command path; table selection topic is added in §3.3.     
> - **Telemetry/Command Log** subscribes to the above plus command topics to build a timeline.
>     

---

### 3.2 Canonical Dashboard Topics via Shim (Option B)

If the UI prefers a compact data model, the shim node republishes:

**Published by shim**

- `/gnc/telemetry` — `space_station_gnc_msgs/msg/GncTelemetry`    
- `/gnc/thruster_firings` — `space_station_gnc_msgs/msg/ThrusterFiringArray`    
- `/gnc/orbit_vis` (optional) — `space_station_gnc_msgs/msg/OrbitVis`    

**Subscribed by shim (from existing system)**

- Reads from the topics in §3.1 and converts them into the canonical messages above.    

**Accepted by shim (from UI)**

- `/gnc/mode_actuation` — `std_msgs/msg/String` (`"cmg"|"thruster"|"thruster_auto"|"thruster_manual"`)    
- `/gnc/attitude_target` — `geometry_msgs/msg/Quaternion`    
- `/gnc/attitude_overwrite` — `geometry_msgs/msg/Quaternion`    
- `/gnc/select_thruster_table` — `std_msgs/msg/String`    
- Manual thruster commands for the incident demo (see §10)    

This keeps the UI stable while allowing internal refactors.

---

### 3.3 Services (optional)

- `/gnc/srv/schedule_command` — `ScheduleCommand.srv`    
- `/gnc/srv/get_command_queue` — returns queue state for the dashboard    
- `/gnc/srv/get_thruster_catalog` — returns IDs and geometry for UI lists    

> If services already exist for scheduling or catalogs, prefer those. Otherwise the shim provides them.

---

### 3.4 Parameters

- `~thruster_table_path` (string) — YAML path (launch-time default)    
- `~telemetry_rate_hz` (double, default 10.0)    
- `~orbit_stub.enable` (bool, default true)    

---

## 4. Message Schemas (for the shim)

If using Option A exclusively, this section can be skipped. For Option B, the following canonical messages are used.

`GncTelemetry.msg`

```
builtin_interfaces/Time stamp
geometry_msgs/Quaternion attitude_quat
geometry_msgs/Vector3    angular_rate_body
float32                  attitude_error_deg
string                   actuation_mode      # "cmg" | "thruster" | "thruster_auto" | "thruster_manual"
string[]                 active_thrusters
geometry_msgs/Vector3    cmg_torque_body
uint8                    status_led          # 0=RED, 1=YELLOW, 2=GREEN
```

`ThrusterFiring.msg`

```
string  id
float32 thrust_N
float32 duration_s
```

`ThrusterFiringArray.msg`

```
builtin_interfaces/Time stamp
ThrusterFiring[]        firings
```

`OrbitVis.msg` (optional)

```
builtin_interfaces/Time stamp
float64 subsat_point_lat
float64 subsat_point_lon
bool    is_sunlit
float32 beta_angle_deg
```

`ScheduleCommand.srv`

```
# Request
string utc_iso8601
string command_type      # "maintain_attitude" | "transition_orbit" | ...
string payload           # JSON string

# Response
bool   accepted
string queue_id
```

---

## 5. Thruster Table Format (YAML)

`config/thruster_tables/nominal_table.yaml`

```yaml
thrusters:
  - id: "+X1"
    position_m: [1.2, 0.0, 0.0]
    direction_body: [1.0, 0.0, 0.0]
    max_thrust_N: 90.0
  - id: "-X1"
    position_m: [-1.2, 0.0, 0.0]
    direction_body: [-1.0, 0.0, 0.0]
    max_thrust_N: 90.0
  - id: "+Y2"
    position_m: [0.0, 1.2, 0.0]
    direction_body: [0.0, 1.0, 0.0]
    max_thrust_N: 90.0
  - id: "-Y2"
    position_m: [0.0, -1.2, 0.0]
    direction_body: [0.0, -1.0, 0.0]
    max_thrust_N: 90.0

default_firing_profile:
  min_duration_s: 0.2
  max_duration_s: 3.0
```

`config/thruster_tables/emergency_mode.yaml` can be a subset or altered magnitudes.

---

## 6. Expected Outputs (for the dashboard)

- **High-rate state:** `/gnc/telemetry` at 10 Hz (shim) or equivalent set of **existing** topics in §3.1.    
- **Event-like:** `/gnc/thruster_firings` at event times (or derive from `/gnc/thr_thruster_cmd` logs).    
- **Orbit visualization:** `/gnc/orbit_vis` at 1 Hz (stub) or a project propagator.    
- **Command queue:** via service or topic for the UI table.    
- **CSV export:** handled in the UI.
    

---

## 7. Build and Run

### 7.1 Prerequisites

- ROS 2 Humble    
- `colcon`, `rosdep`    
- Web bridge if needed: `rosbridge_server`, `tf2_web_republisher`  

```
sudo apt install ros-humble-rosbridge-server ros-humble-tf2-web-republisher
```

### 7.2 Build

```
cd ~/ros2_ws
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

### 7.3 Run the demo

```
ros2 launch space_station_gnc gnc_demo.launch.py \
  thruster_table:=config/thruster_tables/nominal_table.yaml \
  telemetry_rate_hz:=10.0 \
  orbit_stub:=true
```

Optional bridge:

```
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
# ws://localhost:9090
```

---

## 8. Basic Test Commands

Set mode to CMG:

```
ros2 topic pub --once /gnc/mode_actuation std_msgs/msg/String "{data: cmg}"
```

Set mode to Thruster (automatic):

```
ros2 topic pub --once /gnc/mode_actuation std_msgs/msg/String "{data: thruster}"
```

Target attitude (quaternion):

```
ros2 topic pub --once /gnc/attitude_target geometry_msgs/msg/Quaternion \
"{x: 0.0, y: 0.0, z: 0.0872, w: 0.9962}"
```

Overwrite attitude (debug):

```
ros2 topic pub --once /gnc/attitude_overwrite geometry_msgs/msg/Quaternion \
"{x: 0.0, y: 0.0, z: 0.008727, w: 0.999962}"
```

Select thruster table (through shim):

```
ros2 topic pub --once /gnc/select_thruster_table std_msgs/msg/String \
"{data: nominal_table.yaml}"
```

Echo existing telemetry examples:

```
ros2 topic echo /gnc/tlm/err_angle_deg
ros2 topic echo /gnc/angvel_body
ros2 topic echo /gnc/mode_actuation
```

---

## 9. Dashboard Binding (minimum)

**Subscribe (Option A – existing topics):**

- Attitude & rates: `/gnc/pose_est`, `/gnc/attitude_LVLH`, `/gnc/angvel_body`, `/gnc/tlm/err_angle_deg`, `/gnc/tlm/omega_dps`
    
- CMG & thrusters: `/gnc/cmg_h`, `/gnc/cmg_del`, `/gnc/tlm/tau_cmd`, `/gnc/tlm/tau_from_thr`, `/gnc/tlm/force_norm`, `/gnc/tlm/cmg_unload_active`
    
- Status & flags: `/gnc/tlm/inhibit_flags`
    

**Publish (Option A – existing topics):**

- Mode: `/gnc/mode_actuation`
    
- Thruster commands: `/gnc/thr_thruster_cmd` or `/gnc/thr_duty_cmd` according to current path
    
- Optional test hooks: `/gnc/attitude_overwrite`, `/gnc/angvel_overwrite`
    

**If using Option B (shim),** map to `/gnc/telemetry`, `/gnc/thruster_firings`, `/gnc/orbit_vis`, and publish to `/gnc/attitude_target`, `/gnc/select_thruster_table`, `/gnc/mode_actuation`.

Panel mapping:

- **3D Attitude and Actuator View:** attitude quaternion (`/gnc/pose_est` or shim), `mode_actuation`, CMG vectors (`/gnc/cmg_h`), thruster activity (`/gnc/thr_thruster_cmd` or shim `active_thrusters`).
    
- **Orbit/Illumination View:** `/gnc/orbit_vis` stub or project propagator.
    
- **Actuation Control View:** publish to `/gnc/mode_actuation`, thruster table selection, manual fire/stop (see §10).
    
- **Telemetry/Log View:** subscribe to key tlm and command topics and present a timeline.
    

---

## 10. Incident Estimate Demo: “Nauka-like” Manual Thruster Control

This section adds an incident-response pathway. The operator can switch to **manual thruster authority**, change thruster tables, and issue explicit fire/stop while keeping safety interlocks and audit logs.

### 10.1 Control Modes (extended)

Actuation mode values:

- `"cmg"` — Nominal CMG attitude control (no thruster firing).    
- `"thruster"` or `"thruster_auto"` — Automatic thruster control by GNC loop.    
- `"thruster_manual"` — Operator issues direct fire/stop commands.
    

Topic:

- `/gnc/mode_actuation` — `std_msgs/msg/String`  
    Allowed values: `"cmg"`, `"thruster"` (or `"thruster_auto"`), `"thruster_manual"`.
    

The current mode is also reflected in the dashboard (either from `/gnc/mode_actuation` directly or via shim `/gnc/telemetry.actuation_mode`).

### 10.2 Thruster Table Switching (runtime)

- Launch parameter: `~thruster_table_path`
    
- Runtime topic (shim provides):  
    `/gnc/select_thruster_table` — `std_msgs/msg/String`  
    Example: `"emergency_mode.yaml"`.
    

Apply result is signaled via status LED in `/gnc/telemetry` (shim) and logged.

### 10.3 Manual Thruster Commands

Two integration choices are supported:

**A) Use existing command path:**  
Publish manual commands through the system’s existing topics:

- `/gnc/thr_thruster_cmd` and/or `/gnc/thr_duty_cmd` according to the current command interface.  
    The UI sends the same messages the controller expects. Manual authority is **accepted only** when `/gnc/mode_actuation == "thruster_manual"`.
    

**B) Use shim commands (recommended if A’s message is complex):**

- `/gnc/cmd/thruster_fire` — `space_station_gnc_msgs/msg/ThrusterFireCmd`
    
    ```
    string  id               # e.g., "+X1"
    float32 thrust_fraction  # 0.0–1.0, scaled by table's max_thrust_N
    float32 duration_s
    ```
    
- `/gnc/cmd/thruster_stop` — `space_station_gnc_msgs/msg/ThrusterStopCmd`
    
    ```
    string id
    ```
    
- `/gnc/cmd/abort_all` — `std_msgs/msg/Empty`
    

Shim translates these to the existing thruster command topics.

### 10.4 Safety Interlocks (demo-level)

- **Mode inhibit:** reject in `"cmg"` or `"thruster_auto"`.    
- **Table validation:** `id` must exist in current table.    
- **Rate limiting:** `min_off_time_s`, `min_duration_s`, `max_duration_s` from YAML.    
- **Dead-man:** truncate beyond `max_duration_s`.    
- **Mutual exclusion (optional):** disallow antagonistic pairs.    
- Violations are logged and reflected in the status LED.    

### 10.5 Telemetry and Logging (extensions)

- Every accepted manual firing appears in `/gnc/thruster_firings` (shim) with actual `duration_s`.    
- Command Queue shows `Queued / Executing / Completed / Rejected`.    
- `active_thrusters` lists currently firing IDs in manual mode.    
- Events are time-stamped and tagged with `source="operator"`.
    

### 10.6 UI Binding (minimum)

- **Actuation Control View**    
    - Add **Thruster (Manual)** mode button (publishes `/gnc/mode_actuation`).        
    - Add **Thruster Table** dropdown (publishes `/gnc/select_thruster_table`).        
    - Add thruster grid with **Fire**, **Stop**, and global **Abort All**.        
- **3D Attitude and Actuator View**    
    - Highlight commanded thrusters in red with countdown badge.        
- **Telemetry/Log View**    
    - Timeline of `fire/stop/abort` events and results.
        

### 10.7 Example CLI Commands

Switch to manual thruster mode:

```
ros2 topic pub --once /gnc/mode_actuation std_msgs/msg/String "{data: thruster_manual}"
```

Change thruster table:

```
ros2 topic pub --once /gnc/select_thruster_table std_msgs/msg/String "{data: emergency_mode.yaml}"
```

Manual fire via shim:

```
ros2 topic pub --once /gnc/cmd/thruster_fire space_station_gnc_msgs/msg/ThrusterFireCmd \
'{id: "+X1", thrust_fraction: 0.6, duration_s: 2.0}'
```

Manual stop:

```
ros2 topic pub --once /gnc/cmd/thruster_stop space_station_gnc_msgs/msg/ThrusterStopCmd \
'{id: "+X1"}'
```

Abort all:

```
ros2 topic pub --once /gnc/cmd/abort_all std_msgs/msg/Empty "{}"
```

### 10.8 YAML Additions (per-table defaults)

```yaml
default_firing_profile:
  min_duration_s: 0.2
  max_duration_s: 3.0
  min_off_time_s: 0.1
  disallow_antagonistic_pairs: true
```

---

## Notes on Message Types

- Where a type is marked “assumed,” keep the existing project type if different.    
- If the existing thruster command message is complex, prefer the **shim translation** path so the UI remains simple.    
- If a consolidated quaternion is not available on `/gnc/pose_est`, the shim can derive it from TF or LVLH attitude.    

---

This draft binds the dashboard to your **current topics** while offering a clean canonical layer for UI stability.