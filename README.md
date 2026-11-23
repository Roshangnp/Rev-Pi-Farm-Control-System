# Rev-Pi-Farm-Control-System

Control software for farm equipment (pumps, valves, tanks, RO system) running on
Revolution Pi Connect 4 units. Several RevPis each own the I/O wired to them and
share their devices over the LAN, so a program on any machine can use any device
on the farm without caring where it is wired.

## Repository layout

```
CMakeLists.txt          build for every machine, picks the device config with -DDEVICE_CONFIG
API/
  hardware_setup.csv    list of every device: name, owner IP, interface type, PiCtory pin, range
  include/              the public API: what user programs include
    devices.h           device interfaces (pump, valve, float_switch, sensors, ...)
    config.h            every farm device, plus startup / device sharing functions
  src/
    config/             one config per machine: which devices are local or remote
    devices/            local devices (wired here) and remote devices (owned by another RevPi)
    HAL/                electrical_interface: one PiCtory I/O point
comms/                  line protocol between machines: line_server (port 47100) and remote_link
webUI/                  DEPRECATED web page (not built by default; replaced by console/)
console/                ro_console: keyboard-only terminal UI (RO RevPi HDMI screen, or over SSH)
notifications/          ntfy push notifications (host PC only)
user_space/src/         programs; main_<config>.cpp is built only for that config
```

Each `API/src/*` folder, `comms/`, `webUI/` and `notifications/` has its own README with the details.

## Machines

| Config | Machine | IP | Role |
|---|---|---|---|
| `uppertank` | Upper tank RevPi (MIO + AIO) | 192.168.1.21 | Owns the upper tank float and water level |
| `ro` | RO RevPi (2x DIO, 4x AIO, RS485 relay board) | 192.168.1.20 | Owns the RO system: flows, floats, pressures, pumps, valves |
| `host_pc` | Ubuntu PC | - | No I/O; uses every device remotely, sends ntfy alarm notifications |
| `test` | Test bench (same RevPi as `ro`) | 192.168.1.20 | Example wiring used by the hardware tests |

## Building

Every machine builds from the same repo; only the config changes.

```sh
cmake -B build -DDEVICE_CONFIG=<uppertank|ro|host_pc|test>
cmake --build build -j4
./build/main_<config>
```

There is no default config on purpose: building the wrong one on a RevPi would drive the wrong outputs.
On a fresh RevPi, install the tools first with `sudo apt install build-essential cmake`.

## How a program uses devices

User programs include only `config.h` and talk to devices through their interfaces:

```cpp
#include "config.h"
#include "line_server.h"

int main() {
    attachAllInterfaces();   // bind this machine's I/O to PiCtory

    line_server server;      // port 47100
    addLocalDevices(server); // share this machine's devices with the others
    server.start();

    while (true) {
        bool full = false;
        if (permeate_tank_high_float.readSubmerged(full) && full) feed_pump.setOff();

        server.poll(20);     // handle remote requests; doubles as the loop sleep
    }
}
```

`feed_pump` is a local pump on the RO RevPi and a remote pump everywhere else; the code is the same.
Every call returns `false` on failure (broken wire, unreachable RevPi, ...), so always check it.
Float switches: `readSubmerged` gives `true` when the float is submerged (water at the float),
`false` when it is dry.

## Networking and safety

- RevPis talk over TCP port 47100 (text protocol, no authentication). On each owner, open the
  port only to the machines that use its devices:
  ```sh
  sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<client IP>" port port="47100" protocol="tcp" accept'
  sudo firewall-cmd --reload
  ```
- Watchdog: if a machine that switched an output disconnects or goes silent for 20 s, the owner
  turns its pumps and switched loads off and closes its valves. Network stalls shorter than that
  don't reset anything.
- The web UI is deprecated (2026-11-11): `main_host_pc` no longer serves it. Use `ro_console`
  (`console/README.md`).
- The RS485 relay board has no timeout of its own: if the RevPi stops, relays hold their last state.

## Adding hardware

1. Add the device to `API/hardware_setup.csv`.
2. Declare it in `API/include/config.h`.
3. Wire it as `local_*` in the owner's config and as `remote_*` in every config that uses it
   (see `API/src/config/README.md`).
4. Rebuild the machines whose config changed.

## Non-RevPi boards (CM4 HaLow field nodes)

*Planned, nothing built yet.* A custom Raspberry Pi CM4 carrier board
([cm4_farm_halow_board](../cm4_farm_halow_board)) will replace the WiseConn field hardware. Each of
the 11 boards drives up to 4 latching irrigation valves, reads 1 SDI-12 soil probe and counts 4
flow-meter pulse inputs, all through an STM32 supervisor on a UART, and joins the farm over HaLow.

### The public API doesn't change

A node owns its devices the same way a RevPi does. Programs keep using the same `config.h` names
and `devices.h` interfaces, so `valve_3_1` looks the same to the console, the procedures and the
other machines whether it is a WiseConn zone on emerald-server or a valve on a field node:

```
          devices.h base class  (irrigation, soil_sensor, flow_sensor, pump, ...)
             ▲            ▲              ▲                     ▲
   local_* on a RevPi   local_* on a node   wiseconn_* on host_pc   remote_* everywhere else
   (electrical_interface) (mcu_link)        (WiseConn cloud API)    (remote_link, port 47100)
```

### What gets added

New `local_*` device classes that implement the existing base classes. Instead of an
`electrical_interface` (a PiCtory variable, which only exists on a RevPi) they take the link to the
board's MCU plus a channel or address:

```cpp
mcu_link mcu("/dev/ttyAMA3");                                    // UART3 to the STM32

local_latching_irrigation local_valve_3_1(mcu, /*channel*/ 2, /*pulse_ms*/ 50);
local_sdi12_soil_sensor   local_zone_7_soil(mcu, /*sdi12 addr*/ 0);
local_mcu_flow_sensor     local_main_flow(mcu, /*counter*/ 1);

irrigation&  valve_3_1   = local_valve_3_1;
soil_sensor& zone_7_soil = local_zone_7_soil;
flow_sensor& main_flow   = local_main_flow;
```

These go in a `config_node_<n>.cpp` for each node. On every other machine the node's devices are
the existing `remote_irrigation` / `remote_soil_sensor` / `remote_flow_sensor` on a `remote_link`
to the node, so nothing new is needed there.

### Rules for the new devices

- **Keep the base class the name already has.** The zones (`valve_*`, `overhead_*`,
  `city_water_fill_valve`) are `irrigation`, so the node's valve class implements
  `scheduleIrrigation`, `cancelIrrigation`, `cancelTopIrrigation`, `readScheduledIrrigation` and
  `readOn`. The node keeps its bookings and runs them from its own clock, so an irrigation still
  happens if the network is down.
- **Never block.** `mcu_link` works like `remote_link`: a background thread talks to the STM32 and
  caches the values, reads come from the cache, and commands are queued with a timeout. An SDI-12
  reading takes about a second and must not stall the main loop.
- **Meet the base class's contract.** A latching valve has no position feedback, so `readOn`
  returns the last commanded state. A soil depth reading `-999.9999` is a failed read. Flow
  sensors give a rolling average, like `local_flow_sensor`.

### Moving a zone from WiseConn to a node

Remove it from `API/src/config/wiseconn_farm_devices.cpp` and `wiseconn_remote_devices.cpp`, bind
it as a `local_*` in the node's config, and as a `remote_*` on the node's link in every other
config. The name and the base class stay the same, so programs using it don't change.
