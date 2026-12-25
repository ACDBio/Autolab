# Autolab — Open-Source ESP32 Thermal Control, Cooling Loop & Melting-Point Rig

Autolab is an open-source, DIY thermal control and analytical setup built around an ESP32. It drives a liquid cooling loop (reservoir barrel → PWM radiator → cooled return), an SSR/PWM melting-point heater stage (MPA Device), and a motorized stirrer, while logging multi-sensor temperatures to an SD card and streaming JSON telemetry over Bluetooth Classic to an Android app.

It started as a custom lab rig for condenser cooling and melting-point measurements, and is shared here as a modular, hackable hardware/software base for DIY lab automation.

---

## System Scheme

![Autolab System Scheme](Scheme.png)

### Experimental Topology & Flow

1. **Condenser / Distillation Loop (left):**
   - **T1 (`DS18B20`)** monitors the condenser / hot-side line.
   - **IN: Hot water stream** flows from the condenser into the blue reservoir barrel.
2. **Reservoir Barrel (center):**
   - **T2 (`DS18B20`)** measures liquid temperature inside the blue barrel.
   - **Water stream from the barrel** feeds the radiator/fan cooling rig.
3. **Radiator & Stirrer Rig (right, wooden stand):**
   - **Radiator fan** is driven via **PWM**.
   - **Stirrer** motor (L298N + PWM) is mounted on the rig.
   - **OUT: Cooled water stream** returns cooled liquid toward the white bucket / condenser loop.
4. **MPA Device — Melting-Point Stage (top right):**
   - **T3 (`PT100-MAX31865`)** measures the heated metal block.
   - Heater controlled via SSR/PWM logic (`MPA Heater` / `Heater` channels).
   - Glass capillary / probe inserted vertically into the heated block through the insulated clamping stack.

---

## What It Does

- Reads three physical temperature channels:
  - **T1** (`onetemp`) — DS18B20 #1 on the condenser line.
  - **T2** (`twotemp`) — DS18B20 #2 inside the reservoir barrel.
  - **T3** (`thermotemp`) — PT100 RTD via MAX31865 on the MPA heater block.
- Controls a radiator fan (PWM) for cooling.
- Controls the MPA heater block (SSR on `GPIO 12` with hysteresis or manual mode; UI also exposes PWM/heater controls for extended loops).
- Drives a DC stirrer motor through an L298N.
- Logs data locally to `/templog.txt` on an SD card as JSON lines.
- Streams JSON telemetry over Bluetooth Classic to an Android app (MIT App Inventor).
- Lets you tweak thresholds, sensor selection, intervals, alarms, and manual overrides from the phone UI.

> **Terminology note:** Earlier diagrams/UI labels used `Thermocouple 1/2/3`. Physically, T1 and T2 are **DS18B20** digital 1-Wire thermometers, and T3 is a **PT100 RTD** read by MAX31865. A true K-type thermocouple channel (`Temperature 4 (k)`) exists only as an extension point in the Android UI and is not wired/read by this firmware.

---

## Potential Use Cases

- Custom thermal control / condenser cooling loop experiments.
- Melting-point and thermal-transition measurements with a capillary/probe in the heated MPA block.
- DIY incubation, cooling, or stirring setups.
- Testing closed-loop control logic and sensor logging before scaling up.
- Teaching / prototyping embedded lab automation with ESP32 + Android + Python.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Sensors
        T1["T1 — DS18B20 (Condenser)"]
        T2["T2 — DS18B20 (Barrel)"]
        T3["T3 — PT100 + MAX31865 (MPA Block)"]
    end

    subgraph ESP32["ESP32 Controller"]
        LOOP["Control Logic: Fan / Heater / Stirrer"]
        LOG["SD Logging (/templog.txt)"]
        BT["Bluetooth SPP (JSON stream)"]
    end

    subgraph Actuators
        FAN["Radiator Fan (PWM)"]
        MPA["MPA Heater Stage"]
        MIX["L298N Stirrer"]
    end

    subgraph App["Android App (MIT App Inventor)"]
        DASH["Dashboard & Plot"]
        CTRL["Controls & Thresholds"]
    end

    T1 & T2 & T3 --> LOOP
    LOOP --> FAN & MPA & MIX
    LOOP --> LOG
    LOOP --> BT --> DASH
    CTRL --> BT
```

---

## Hardware Overview & Internal Wiring

![Internal Wiring](Wiring.png)

### Enclosure Layout (`Wiring.png`)

Inside the gray wall-mount control box:

- **Top right:** ESP32 DevKit mounted on perfboard.
- **Center:** Red L298N H-bridge motor driver (with heatsink) for the stirrer.
- **Bottom right:** Adafruit MAX31865 RTD amplifier board with green screw terminal block (PT100 leads).
- **Left:** Yellow XT60 main power connector and buck/power stage under protective sheet.
- **Bottom / perimeter:** Distribution wiring, perfboard, and pass-throughs for sensors/actuators.

### Main Components

| Part | Details |
| :--- | :--- |
| **MCU** | ESP32 DevKit in a gray wall-mount enclosure |
| **Cooling Loop** | Condenser line → blue reservoir barrel → radiator + PWM fan → cooled water bucket/return |
| **MPA Heater Stage** | Metal heater block on green base with white insulated clamping stack, bolts, thermal paste, and vertical capillary/probe holder |
| **Sensors** | T1/T2: 2× DS18B20 (1-Wire); T3: 1× PT100 with Adafruit MAX31865 (`RREF = 430.0`, `RNOMINAL = 100.0`, 2-wire) |
| **Stirrer** | DC motor driven by L298N |
| **Storage** | SPI SD card module |
| **UI** | Android app built in MIT App Inventor, connects via Bluetooth SPP (`ESP32_Fan_Control_N`, PIN `1515`) |

---

## Pinout

| Function | Pin / Interface | Notes |
| :--- | :--- | :--- |
| Heater SSR | `GPIO 12` | Active HIGH (MPA / heater stage) |
| Radiator fan | `GPIO 18` | PWM / software PWM |
| DS18B20 #1 (DQ) | `GPIO 4` | Shared 1-Wire bus (T1) |
| DS18B20 #2 (DQ) | `GPIO 4` | Same 1-Wire bus, different ROM address (T2) |
| PT100 / MAX31865 SCK | `GPIO 14` | Shared HSPI |
| PT100 / MAX31865 MISO | `GPIO 19` | Shared HSPI |
| PT100 / MAX31865 MOSI | `GPIO 23` | Shared HSPI |
| MAX31865 CS | `GPIO 21` | `THERMO_CS` (T3) |
| SD card CS | `GPIO 17` | `HSPI_CS` |
| L298N `EN` | `GPIO 25` | Stirrer speed |
| L298N `IN1` | `GPIO 27` | Direction |
| L298N `IN2` | `GPIO 26` | Direction |

### Temperature Sensor Wiring

1. **T1 — DS18B20 #1 (1-Wire, condenser)**
   - `VDD` → `3.3V`, `GND` → `GND`, `DQ` → `GPIO 4`
2. **T2 — DS18B20 #2 (1-Wire, barrel)**
   - `VDD` → `3.3V`, `GND` → `GND`, `DQ` → `GPIO 4` (same bus as T1)
   - One **4.7 kΩ pull-up** resistor between `GPIO 4` and `3.3V` serves both DS18B20s.
3. **T3 — PT100 RTD via Adafruit MAX31865 (SPI, MPA block)**
   - `RTD+` / `RTD-` → PT100 leads
   - `VIN` → `3.3V`, `GND` → `GND`
   - `SCK` → `GPIO 14`, `MISO` → `GPIO 19`, `MOSI` → `GPIO 23`, `CS` → `GPIO 21`
   - Configured as 2-wire: `thermo.begin(MAX31865_2WIRE);`

### DS18B20 ROM addresses

Hardcoded in the sketch; replace if you swap probes:

```cpp
uint8_t sensor1Address[8] = {0x28, 0x43, 0xB8, 0xBB, 0x00, 0x00, 0x00, 0x46};
uint8_t sensor2Address[8] = {0x28, 0x72, 0x69, 0x35, 0x00, 0x00, 0x00, 0xC3};
```

---

## Firmware Notes

- SD card and MAX31865 share HSPI; CS lines are switched in software.
- `tar_sensor` selects the main control sensor: `1` = T1 (DS18B20 #1), `2` = T2 (DS18B20 #2), `3` = T3 (PT100).
- `heaterSensor` selects which probe feeds the heater thermostat independently (`1`, `2`, or `3`).
- Fan auto mode maps temperature between `temperatureThreshold_low` and `temperatureThreshold_high` into `[fan_pwm_min, fan_pwm_max]`.
- Heater auto mode is a simple hysteresis thermostat (`heaterThresholdLow` / `heaterThresholdHigh`).
- Both fan and heater have manual override modes.
- SD logging is enabled with `write_SD:1`, writes a header row first, then appends JSON lines.
- `clear_SD:1` deletes `/templog.txt` and recreates it with a fresh header.

### Libraries

- `DS18B20`
- `BluetoothSerial` (ESP32 core)
- `SPI`, `SD` (built-in)
- `Adafruit_MAX31865`
- `L298N`

---

## Bluetooth Commands

Device name: `ESP32_Fan_Control_N`  
PIN: `1515`  
Commands are plain ASCII strings read via `SerialBT.readString()`.

| Command | Example | Meaning |
| :--- | :--- | :--- |
| `heater_low:<float>` | `heater_low:20.0` | Heater lower threshold |
| `heater_high:<float>` | `heater_high:22.0` | Heater upper threshold |
| `heater_manual:<0\|1>` | `heater_manual:1` | Heater manual mode |
| `heater_state:<0\|1>` | `heater_state:1` | Manual heater ON/OFF |
| `heater_sensor:<1\|2\|3>` | `heater_sensor:3` | Heater feedback sensor (T1/T2/T3) |
| `threshold_low:<float>` | `threshold_low:25.0` | Fan auto low threshold |
| `threshold_high:<float>` | `threshold_high:40.0` | Fan auto high threshold |
| `manual:<0\|1>` | `manual:1` | Fan manual mode |
| `speed:<int>` | `speed:50` | Fan duty % in manual mode |
| `fan_pwm_min:<int>` | `fan_pwm_min:20` | Min auto fan PWM |
| `fan_pwm_max:<int>` | `fan_pwm_max:100` | Max auto fan PWM |
| `compar_sensor:<int>` | `compar_sensor:1` | Comparison sensor |
| `set_mixspeed:<0-255>` | `set_mixspeed:120` | Stirrer speed (`0` = stop) |
| `fan_int:<ms>` | `fan_int:100` | Fan loop interval |
| `temp_int:<ms>` | `temp_int:500` | Sensor polling interval |
| `ds_int:<ms>` | `ds_int:1000` | Bluetooth telemetry interval |
| `tar_sensor:<1\|2\|3>` | `tar_sensor:3` | Main target sensor (T1/T2/T3) |
| `setid:<int>` | `setid:101` | Experiment ID + reset timer |
| `write_SD:<0\|1>` | `write_SD:1` | Enable SD logging |
| `clear_SD:<1>` | `clear_SD:1` | Reset `/templog.txt` |

---

## Telemetry Format

Every `dataSendInterval` (default 1000 ms) the ESP32 sends a JSON object over Bluetooth and, if enabled, appends the same line to `/templog.txt`:

```json
{
  "temperature": 24.50,
  "onetemp": 24.10,
  "twotemp": 24.80,
  "tempdiff": 0.40,
  "dutyPercent": 20,
  "manualMode": 0,
  "pwmValue": 35,
  "thresholdLow": 25.0,
  "thresholdHigh": 40.0,
  "fanPwmMin": 20,
  "fanPwmMax": 100,
  "tempInterval": 500,
  "fanInterval": 100,
  "dataSendInterval": 1000,
  "mins": 12,
  "elapsedMins": 12,
  "expID": 101,
  "ishead": 0,
  "writeon": 1,
  "tarSensor": 3,
  "thermotemp": 24.60,
  "heaterState": 1,
  "heaterThresholdLow": 20.0,
  "heaterThresholdHigh": 22.0,
  "heaterSensor": 3,
  "heaterManualMode": 0
}
```

- `"ishead": 1` — header line written when the file is created.
- `"ishead": 0` — normal measurement line.

---

## Quick Python Log Plotter

```python
import json
from pathlib import Path
import matplotlib.pyplot as plt


def load_log(path: Path):
    rows = []
    with path.open() as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                rows.append(json.loads(line))
            except json.JSONDecodeError:
                continue
    return [r for r in rows if r.get("ishead", 0) == 0]


def plot_run(rows, out="thermal_run.png"):
    t = [r["elapsedMins"] for r in rows]
    fig, ax = plt.subplots()
    for key in ("temperature", "onetemp", "twotemp", "thermotemp"):
        if rows and key in rows[0]:
            ax.plot(t, [r[key] for r in rows], label=key)
    ax.set_xlabel("Elapsed time (min)")
    ax.set_ylabel("Temperature (°C)")
    ax.legend()
    ax.grid(True)
    fig.savefig(out, dpi=150)


if __name__ == "__main__":
    data = load_log(Path("templog.txt"))
    plot_run(data)
```

---

## Android Application (MIT App Inventor)

The Android app is a dark-themed Bluetooth SPP dashboard. Source (`.aia`), bundle (`.aab`), and prebuilt APK (`.apk`) are included in the repository.

### Interface Screenshots

| Dashboard & Stirrer / MPA Controls | MPA Heater & Main Heater / Logging |
| :---: | :---: |
| ![Interface 1](Interface1.png) | ![Interface 2](Interface2.png) |

| Heater / Radiator / Alarms | Alarms, Fan Limits & Plotting |
| :---: | :---: |
| ![Interface 3](Interface3.png) | ![Interface 4](Interface4.png) |

### Features

- **Live Status:** T1/T2 (DS18B20), T3 (`pt` / PT100), T4 (`k` / external K-type placeholder), Heater State, MPA Heater State, Target Sensor, Temp Diff, PWM values, elapsed time.
- **Freeze / Clear Temps:** Pauses UI updates or resets displayed temperature fields.
- **Stirrer Controls:** Magnetic stirrer toggles and manual mechanical stirrer speed slider.
- **Heater & MPA Controls:** Manual ON/OFF, sensor selection, low/high thresholds, manual sliders, plus extended fields for PID (`Kp`, `Ki`, `Kd`), max PWM limit, and ramp rate.
- **Radiator / Fan Controls:** Manual/auto mode toggles, min/max PWM limits, fan cycle interval, temp query interval, and manual speed slider.
- **Logging Controls:** `Write SD` toggle, `Clear SD`, and `Set Experiment ID`.
- **Alarms & Plotting:** High/low temperature alarm toggles per sensor and an integrated trend plotter (`Plot Sensor N`, `Clear`).

> **Extension note:** Some UI controls (PID, MPA heater, magnetic stirrer, K-type channel T4) belong to the broader multi-loop concept and are not parsed by the current `.ino` shim firmware unless extended or paired with a companion node.

---

## Setup & Usage

1. Wire the sensors, SSR, fan driver, L298N, SD card, and MAX31865 according to the pinout and `Wiring.png`.
2. Put a 4.7 kΩ pull-up on the DS18B20 data line (`GPIO 4`) to `3.3V`.
3. Flash `CURSYS_heater_logic_shim_tempctrl_ext_seploops_json_dsctrl_twot.ino` to the ESP32.
4. Install `ESP32_MS_Cooling_Automation_supfast_SD_twotemp_copy_checkpoint2.apk` on Android (or open the `.aia` in MIT App Inventor).
5. Pair the phone with `ESP32_Fan_Control_N` (PIN `1515`).
6. Open the app and press **Connect**.
7. Configure target/heater sensors and thresholds, or switch to manual control.
8. Set Experiment ID and enable `Write SD` to record `/templog.txt`.

---

## Safety & Known Issues

- **SSR safety:** Solid-state relays can fail shorted. Add a hardware thermal fuse / thermal switch in series with the heater block for unattended melting-point runs.
- **GPIO 12 strapping pin:** GPIO 12 is a boot strapping pin on ESP32. Ensure the SSR input does not pull it HIGH at boot (use a pull-down / buffer if needed).
- **Software PWM:** Fan PWM uses `delay()` in the main loop. It works, but it blocks Bluetooth and sensor reads. Prefer migrating to ESP32 LEDC hardware PWM on GPIO 18.
- **No hard thermal cutoff in firmware:** Hysteresis alone is not enough for unattended heating. Add a software hard-max check (`heatertemp > MAX_SAFE_TEMP` -> force OFF).
- **Invalid sensor readings:** `ds.getTempC()` and `thermo.temperature()` can return `-127` or `NaN`. Heater control should ignore invalid readings instead of heating blindly.
- **Hardcoded DS18B20 addresses:** Replace if you change probes.
- **`TempDiff` calculation:** Currently computes `currentTemp - currentTemp1` rather than using `compar_sensor`.
- **Legacy prefixes:** `CURSYS_` and `ESP32_MS_Cooling_Automation_...` are kept so existing links/builds do not break.

---
## Recorded Run: Ethanol Distillation (`templog_ethanol.txt`)

![Temperature vs. Time (Experiment 0)](Experiment0_plot.png)

### Run Summary (`expID = 0`)

- **Log:** `templog_ethanol.txt` (JSON Lines, ~1 Hz).
- **Version note:** Recorded with an earlier two-sensor firmware/app version (before `thermotemp`, `heaterState`, and MPA/PT100 fields were added).
- **Sensors:**
  - `Sensor 1 (onetemp)` — DS18B20 #1 on the condenser / vapor line.
  - `Sensor 2 (twotemp)` — DS18B20 #2 in the cooling reservoir barrel.
- **Cooling control:** fan in auto mode (`manualMode = 0`), `thresholdLow = 15.0 °C`, `thresholdHigh = 30.0 °C`, `fanPwmMin = 10`, `fanPwmMax = 100`, giving `pwmValue = 46`.
- **Observed behavior:**
  - Before heating (~55–59.5 min): both sensors near ambient (`onetemp ≈ 22.6 °C`, `twotemp ≈ 21.8 °C`).
  - Heating / distillation onset (~59.5–63.2 min): `onetemp` rises sharply to `98.44 °C` (while `twotemp = 21.87 °C` at 63.2 min).
  - Plateau (~63–73+ min): `onetemp` holds around `98–99 °C`; reservoir temperature `twotemp` stays flat around `21.8 °C`, confirming the cooling loop maintains a stable cold side during boiling.

Analysis notebook: `Templog_proc.ipynb`.


## Repository Structure

```text
.
├── CURSYS_heater_logic_shim_tempctrl_ext_seploops_json_dsctrl_twot.ino
├── ESP32_MS_Cooling_Automation_supfast_SD_twotemp_copy_checkpoint2.aab
├── ESP32_MS_Cooling_Automation_supfast_SD_twotemp_copy_checkpoint2.aia
├── ESP32_MS_Cooling_Automation_supfast_SD_twotemp_copy_checkpoint2.apk
├── Interface1.png
├── Interface2.png
├── Interface3.png
├── Interface4.png
├── Scheme.png
├── Wiring.png
└── README.md
```

---

## License

- Code: MIT (or your preferred OSI license).
- Hardware design & documentation: CERN-OHL-S / CC-BY-SA 4.0 recommended for open-source lab hardware.
