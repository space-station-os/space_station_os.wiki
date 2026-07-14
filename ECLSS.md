# Environmental Control and Life Support Systems (ECLSS)

The Environmental Control and Life Support System keeps the crew alive by
revitalizing air, recovering water, and generating oxygen in a closed loop. In
Space Station OS this is implemented as the `ssos_eclss` package, coordinated by
`ssos_core` (system manager) and driven by `ssos_sim` (simulation controller).

This page describes the current SSOS ECLSS architecture. The older
`space_station_eclss` package (action-server based ARS/ORS/WRS) is retained as a
legacy reference and is being superseded by the design below.

---

## Design principles

- **Physics / ROS separation.** The subsystem physics live in plain C++ model
  classes with no ROS dependency (`src/ars`, `src/cabin`, `src/ogs`, `src/wrs`,
  `src/sabatier`, `src/crew`, `src/common`). Thin ROS 2 nodes
  (`src/nodes/*_node.cpp`) wrap the models, publish telemetry, and honor sim
  time. This keeps the physics unit-testable and reusable outside ROS.
- **Closed loop over a mass-flow bus.** Subsystems exchange mass flows (CO2,
  O2, water, urine) as `/ssos/...` topics in kg/day, so the loop can be traced,
  logged, and validated for conservation.
- **Coordinated, not hard-wired.** Every node registers with the system manager
  and reports health; the simulation controller owns the clock, initial
  conditions, and fault schedule.

---

## Closed-loop overview

```text
        O2 (/ssos/ogs/o2_kg_day)
   ┌───────────────────────────────────────────────┐
   │                                                 │
   ▼                                                 │
┌──────┐  CO2, latent H2O, urine, demands        ┌───┴───┐
│ CREW │────────────────────────────────────────►│ CABIN │  cabin CO2 ppm, O2%
└──────┘  O2 + potable water consumed            └───┬───┘
   ▲                                                 │ /ssos/cabin/co2_ppm
   │ potable water                                   ▼
   │                                             ┌───────┐  removes CO2
   │                                             │  ARS  │  (4-bed CDRA)
   │                                             └───┬───┘
   │                          /ssos/ars/co2_removal_kg_day
   │                                                 ▼
   │                       H2 (from OGS)      ┌────────────┐  CO2 + H2
   │                    ┌────────────────────►│  SABATIER  │  → CH4 (vent) + H2O
   │                    │                      └─────┬──────┘
   │                    │        /ssos/sabatier/water_kg_day
┌──┴───┐  O2 to cabin   │                            ▼
│ OGS  │◄───────────────┘   urine + latent   ┌───────────────┐
│electro│  feedwater  ◄────────────────────── │      WRS      │  UPA + WPA,
└──────┘  /ssos/wrs/potable_available_kg      │ potable /     │  potable +
          /ssos/ogs/water_demand_kg_day       │ wastewater    │  wastewater tanks
                                              └───────────────┘
```

Flow in words:

1. **Crew** consume O2 and potable water; produce CO2, latent water (humidity),
   and urine, following a diurnal activity schedule.
2. **Cabin** mixes the atmosphere: adds crew CO2, subtracts ARS removal, adds
   OGS O2, subtracts crew O2 use, and publishes cabin CO2 ppm and O2%.
3. **ARS** (4-bed molecular sieve CDRA) removes CO2 and moisture from the cabin
   and hands the CO2 to Sabatier.
4. **Sabatier** reacts CO2 (from ARS) with H2 (from OGS electrolysis) to produce
   methane (vented) and water, which is sent to WRS.
5. **WRS** (UPA + WPA) processes urine, cabin condensate, and Sabatier water into
   potable water for the crew plus wastewater, and supplies feedwater to OGS.
6. **OGS** electrolyzes WRS water into O2 (returned to the cabin) and H2 (sent to
   Sabatier), closing the oxygen loop.

---

## Subsystem nodes

| Node | Package path | Role |
|------|--------------|------|
| `crew_node` | `ssos_eclss/src/nodes/crew_node.cpp` | Crew metabolic model: O2/water consumption, CO2/urine/latent-water production on a diurnal schedule |
| `cabin_node` | `.../cabin_node.cpp` | Cabin atmosphere: gas mixing, CO2 ppm / O2%, leak model |
| `ars_node` | `.../ars_node.cpp` | Air Revitalization: 4-bed CDRA cycle, CO2 removal, bed states |
| `sabatier_node` | `.../sabatier_node.cpp` | Sabatier reactor: CO2 + H2 to methane + water |
| `wrs_node` | `.../wrs_node.cpp` | Water Recovery: UPA/WPA multi-stage purification, potable + wastewater tanks |
| `ogs_node` | `.../ogs_node.cpp` | Oxygen Generation: electrolysis stack, O2 to cabin, H2 to Sabatier |
| `eclss_diagnostics` | `.../eclss_diagnostics.cpp` | Aggregated ECLSS diagnostics |
| `eclss_parameter_bridge` | `.../eclss_parameter_bridge.cpp` | Live parameter updates to the physics models |

---

## ROS 2 interfaces

### Mass-flow topics (all `std_msgs/Float64`, kg/day unless noted)

| Producer | Topic | Consumers |
|----------|-------|-----------|
| Crew | `/ssos/crew/co2_kg_day` | Cabin |
| Crew | `/ssos/crew/o2_consumption_kg_day` | Cabin |
| Crew | `/ssos/crew/urine_kg_day` | WRS |
| Crew | `/ssos/crew/potable_demand_kg_day` | WRS |
| Crew | `/ssos/crew/latent_water_kg_day` | WRS |
| Cabin | `/ssos/cabin/co2_ppm` (ppm) | ARS |
| ARS | `/ssos/ars/co2_removal_kg_day` | Cabin, Sabatier |
| Sabatier | `/ssos/sabatier/water_kg_day` | WRS |
| WRS | `/ssos/wrs/potable_available_kg` (kg) | OGS |
| WRS | `/ssos/wrs/potable_kg_day` | telemetry |
| WRS | `/ssos/wrs/wastewater_kg` (kg) | telemetry |
| OGS | `/ssos/ogs/water_demand_kg_day` | WRS |
| OGS | `/ssos/ogs/o2_kg_day` | Cabin, Sabatier |

### Health and status

- Each node publishes `/ssos/<subsystem>/heartbeat`
  (`diagnostic_msgs/DiagnosticStatus`) and `/ssos/<subsystem>/diagnostics`.
- ARS additionally publishes `/ssos/ars/cycle_phase` and `/ssos/ars/bed_states`.
- Any node that detects a fault publishes `/ssos/fault_event`
  (`space_station_interfaces/FaultEvent`).

---

## Coordination layer

### `ssos_core` — system manager

- Service `/ssos/register_subsystem`
  (`space_station_interfaces/srv/RegisterSubsystem`): each node registers on
  startup.
- Subscribes to all subsystem heartbeats and `/ssos/fault_event`.
- Publishes the aggregated `/ssos/system_state`.

### `ssos_sim` — simulation controller

- Publishes `/clock` (sim time) and `/sim/world_state`.
- Service `/sim/inject_fault` (`space_station_interfaces/srv/InjectFault`).
- Loads scenarios from `ssos_sim/scenarios/*.yaml`
  (for example `nominal_scene.yaml`, `eclss_o2_sensor.yaml`).
- Key parameters: `time_scale` (0 pauses the sim, positive values set speed),
  `scenario_file`, `sim_rate_hz`, `sim_duration_s`, and `ic.*` initial
  conditions (altitude, orbital velocity, atmospheric O2/CO2, cabin
  pressure/temp, solar flux, eclipse).

**Sim clock and pause.** Nodes honor `use_sim_time`. Setting
`time_scale` to 0 on the simulation controller freezes the clock, so all
subsystems hold state; a positive value resumes. This supports pausing to read
telemetry or let an external agent plan before resuming.

---

## Faults

- Fault models live in `ssos_eclss/src/faults`
  (`sensor_fault`, `actuator_fault`, `thermal_fault`, `fault_injector`,
  `fault_types`).
- The catalog is defined in `ssos_eclss/config/fault_definitions.yaml`.
- Faults are triggered on demand via `/sim/inject_fault`, or on a schedule via a
  loaded scenario YAML. Spontaneous faults are off by default
  (`enable_auto_faults` is false).

See [fault_catalog.md](../../ssos_eclss/docs/fault_catalog.md).

---

## Configuration

Per-subsystem parameters are in `ssos_eclss/config/`:

`ars_parameters.yaml`, `cabin_parameters.yaml`, `crew_parameters.yaml`,
`crew_profiles.yaml`, `ogs_parameters.yaml`, `sabatier_parameters.yaml`,
`wrs_parameters.yaml`, and `fault_definitions.yaml`.

All tunable physics values are exposed as ROS 2 parameters and can be updated
live through the parameter bridge. See
[parameters.md](../../ssos_eclss/docs/parameters.md).

---

## Running

Full ECLSS (all subsystems plus the coordination layer):

```bash
ros2 launch ssos_eclss eclss.launch.py
```

With a fault scenario:

```bash
ros2 launch ssos_eclss eclss_with_faults.launch.py
```

Vertical slices (single subsystem, useful for development and validation):

```bash
ros2 launch ssos_eclss ars_only.launch.py
ros2 launch ssos_eclss wrs_only.launch.py
ros2 launch ssos_eclss ogs_only.launch.py
```

The full station (ECLSS + core + sim + mission-control GUI) launches with:

```bash
ros2 launch space_station space_station.launch.py
# or, via pixi:  pixi run station
```

---

## Further reading

- [Architecture](../../ssos_eclss/docs/architecture.md)
- [ARS](../../ssos_eclss/docs/ARS.md) ·
  [WRS](../../ssos_eclss/docs/WRS.md) ·
  [OGS](../../ssos_eclss/docs/OGS.md)
- [Parameters](../../ssos_eclss/docs/parameters.md)
- [Fault catalog](../../ssos_eclss/docs/fault_catalog.md)
- [Validation](../../ssos_eclss/docs/validation.md)

---

## Reference

[NASA technical standards for life-critical systems](https://www.nasa.gov/wp-content/uploads/2023/07/eclss-technical-brief-ochmo.pdf)

<img width="592" height="370" alt="ECLSS overview" src="https://github.com/user-attachments/assets/e8e29b49-b282-4fe6-a20e-aaec5a99b861" />
