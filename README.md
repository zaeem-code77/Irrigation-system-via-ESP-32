# Intelligent Plant Irrigation System Using ESP32

An embedded-systems project proposing automated plant irrigation with reservoir water-level monitoring, soil-moisture-based pump control, and fail-safe operation.

**Project status:** Proposed / In development  
**Course:** Embedded Systems (Theory)  
**University:** University of Management and Technology (UMT), Lahore  
**Semester:** V — Fall 2026

## Overview

This project uses an ESP32 microcontroller to monitor reservoir water level and soil moisture before deciding whether irrigation is required. It aims to reduce unnecessary watering and prevent pump damage caused by running the pump without sufficient water.

The project also explores embedded-systems concepts such as GPIO, analog-to-digital conversion (ADC), hardware timers, and direct register-level peripheral control.

## Problem Statement

Manual irrigation can waste water, while operating a pump with an empty reservoir can damage it. The proposed system uses two stages:

1. Measure reservoir water level and verify water availability.
2. Measure soil moisture and operate the pump only when irrigation is needed and safety conditions are satisfied.

## Objectives

- Estimate reservoir water level from 0% to 100%.
- Indicate low, intermediate, and sufficient water levels.
- Calibrate soil-moisture readings and use lower and upper control thresholds.
- Prevent dry running, excessive pumping, and unsafe operation.
- Demonstrate GPIO, ADC, and timer operations, including register-level control.
- Compare selected register-level implementations with equivalent Arduino APIs.
- Evaluate calibration, pump safety, and water-use estimates.

## System Architecture

```text
Ultrasonic Sensor ──────┐
                        ├──> ESP32 Controller
Soil Moisture Sensor ───┘          |
                                   v
                         Irrigation Decision
                                   |
                     ┌─────────────┴─────────────┐
                     v                           v
               Pump Driver                LEDs and Buzzer
                     |
                     v
                 DC Water Pump

             Serial Monitoring / Optional LCD
```

### Main operating sequence

1. Read the ultrasonic sensor and estimate reservoir level.
2. Validate the sensor reading.
3. Read the soil-moisture sensor.
4. Check whether the soil is below the lower moisture threshold.
5. Verify that sufficient water is available.
6. Run the pump only if all required safety conditions are satisfied.
7. Stop pumping when the upper moisture threshold is reached, water becomes insufficient, a sensor reading is invalid, or a runtime timeout occurs.
8. Continue monitoring.

## Hardware Components

The following components are proposed for the prototype.

| Component | Purpose |
|---|---|
| ESP32 development board | Main controller |
| Ultrasonic sensor | Reservoir distance and water-level measurement |
| Capacitive soil-moisture sensor | Soil moisture measurement |
| DC water pump | Water delivery |
| Rated pump driver | Safe pump switching |
| LEDs and buzzer | Status indication and warnings |
| Hardware power switch | Disconnecting the system |
| Breadboard and jumper wires | Prototyping and connections |
| Separate pump supply | Appropriate pump power |
| Optional LCD | Displaying readings and status |
| Reservoir, tubing, pot, and soil | Physical irrigation setup |

**Before wiring:** Confirm the exact ESP32 variant, sensor models, driver, GPIO assignments, and power-supply ratings.

## Operating Logic

### 1. Reservoir level monitoring

The ultrasonic sensor measures the distance between the sensor and the water surface. Distance is estimated as:

`d = c × t / 2`

Where `d` is distance, `c` is the speed of sound, and `t` is the echo duration.

After calibrating the empty and full reservoir distances:

`Water level (%) = 100 × (d_empty − d) / (d_empty − d_full)`

The calculated result is limited to 0–100%.

Proposed reservoir indicators:

- **Red:** Water level below 25%.
- **Yellow:** Intermediate level.
- **Green:** Water level above 80%.
- **Low-water warning:** Alert the user when water is insufficient for safe irrigation.

Actual calibration and the sensor's operating range must be verified for the reservoir being used.

### 2. Soil-moisture monitoring

The capacitive soil-moisture sensor provides an analog reading to the ESP32 ADC. Dry and wet reference readings will be measured experimentally.

The proposed empirical moisture index is:

`Moisture index (%) = 100 × (A − A_dry) / (A_wet − A_dry)`

Where `A` is the current ADC reading, `A_dry` is the calibrated dry-soil reading, and `A_wet` is the calibrated wet-soil reading. The result is clamped to 0–100%.

This is an empirical index, not a direct measurement of volumetric water content. Sensor response and reading direction must be verified during calibration.

### 3. Automatic irrigation

Two moisture thresholds provide hysteresis and help reduce frequent pump switching:

- **Lower threshold:** Irrigation may begin when soil becomes sufficiently dry.
- **Upper threshold:** Irrigation stops when the target moisture level is reached.

The pump is permitted to run only when irrigation is required, the reservoir reading is valid, and sufficient water is available.

### 4. Proposed indicators

| Indicator | Meaning |
|---|---|
| Red LED | Soil is dry |
| Blue LED | Soil moisture is adequate |
| Green LED | Pump is operating |
| Yellow LED | Water is insufficient |
| Buzzer | Warning or fault notification |

Final indicator behavior will be confirmed during implementation.

## Safety Features

- **Dry-run prevention:** Do not operate the pump when water is insufficient.
- **Sensor-fault handling:** Invalid or disconnected sensor readings must inhibit pumping or stop an active pump.
- **Maximum runtime:** Stop the pump when its permitted runtime is exceeded.
- **Safe reset:** The pump must default to OFF after reset.
- **Emergency disconnection:** Provide a hardware switch that disconnects the entire system.
- **Electrical protection:** Use a suitably rated driver, separate pump supply, and appropriate protection.
- **Priority shutdown:** Safety conditions override irrigation requests.

Check the ultrasonic sensor's echo voltage against the ESP32 input limits and use level protection where required. Never connect a pump directly to an ESP32 GPIO pin.

## Embedded Systems Concepts

This project is intended to demonstrate:

- GPIO input and output configuration.
- ADC configuration and analog sensor acquisition.
- Hardware timers and timing measurements.
- Direct register-level peripheral access.
- Comparison of register-level code with Arduino APIs.
- State-machine-based control logic.
- Sensor calibration and threshold selection.
- Fault handling and fail-safe operation.
- Experimental data collection and graphical analysis.

Register configuration depends on the exact ESP32 chip variant and will be based on its corresponding technical reference manual.

## Software and Development Tools

| Tool | Purpose |
|---|---|
| Arduino IDE | Firmware development and upload |
| ESP32 technical reference manual | Peripheral and register configuration |
| KiCad | Circuit diagrams |
| Wokwi, where supported | Simulation |
| Python | Data analysis and plotting |
| Git and GitHub | Version control and documentation |

Simulation alone does not verify physical wiring, register behavior, or pump safety. These must also be tested on hardware.

## Calibration and Testing Plan

The following tests are planned; results will be added after implementation.

| Test | Planned procedure | Evaluation |
|---|---|---|
| Reservoir calibration | Test five known water levels | Compare reference and estimated levels |
| Soil calibration | Record dry and wet readings three times | Plot ADC readings and select thresholds |
| Low-water protection | Request irrigation with insufficient water | Confirm pump remains off or stops |
| Sensor-fault handling | Disconnect or invalidate a sensor reading | Confirm safe pump behavior |
| Runtime timeout | Allow a pump request to reach its time limit | Confirm automatic shutdown |
| Emergency switch | Operate the hardware disconnect | Confirm system disconnection |
| Water-use estimation | Collect water during a timed pump run | Compare estimated and collected volume |
| Register validation | Inspect configuration and measure timing | Compare against intended behavior |

### Proposed acceptance criteria

- Low-water, timeout, and sensor-fault tests must prevent unsafe pumping.
- Reservoir calibration will be evaluated against five known levels.
- Moisture thresholds will be based on measured dry and wet readings.
- Water-use estimates will be compared with measured quantities.
- Deviations, limitations, and test results will be documented.

No experimental performance or water-saving percentage is claimed before testing.

## Water-Use Estimation

The proposed method estimates delivered water from calibrated flow rate and pump runtime.

For example, collecting 200 mL in two minutes gives an estimated flow rate of 100 mL/min. At the same assumed flow rate, a three-minute run corresponds to 300 mL.

This is an illustrative calculation, not an experimental result. Actual flow may vary with supply voltage, reservoir height, tubing, and pump conditions.

## Estimated Budget

Planning estimates from the project proposal, in Pakistani rupees (PKR):

| Component / Allowance | Estimated Cost |
|---|---:|
| ESP32 | PKR 1,150 |
| Ultrasonic and soil sensors | PKR 385 |
| Pump and driver | PKR 520 |
| Optional LCD | PKR 580 |
| Buzzer, LEDs, resistors, and switch | PKR 215 |
| Breadboard and wires | PKR 570 |
| Pipe, reservoir, pot, and soil | PKR 650 |
| Supply and protection | PKR 500 |
| Reserve | PKR 430 |
| **Target allocation** | **PKR 5,000** |
| **Maximum allocation** | **PKR 6,000** |

These are planning estimates, not confirmed supplier prices. Check actual prices and component compatibility before purchasing. The LCD is optional.

## Planned Repository Structure

```text
Irrigation-system-via-ESP-32/
├── README.md
├── P01_Irrigation.pdf
├── src/
│   └── irrigation.ino
├── diagrams/
│   └── system-architecture.png
├── hardware/
│   └── wiring-diagram.png
├── docs/
│   └── calibration-and-test-results.md
└── results/
    └── plots/
```

This is a proposed structure. Some files and folders may not exist yet; add them as the firmware, diagrams, documentation, and results are produced.

## Getting Started

### Prerequisites

- ESP32 development board with its exact chip variant identified.
- Arduino IDE and the appropriate ESP32 board support.
- Selected sensors, pump driver, and suitable power supplies.
- Verified wiring diagram.
- USB data cable compatible with the board.

### Setup

1. Install Arduino IDE.
2. Install the appropriate ESP32 board support package.
3. Connect the ESP32 and identify the board model and serial port.
4. Add the firmware source when it is available.
5. Configure GPIO pins according to the verified wiring diagram.
6. Calibrate the sensors before enabling automatic irrigation.
7. Test safety logic with the pump disconnected before controlled hardware testing.

**Firmware and pin assignments are not yet specified in the proposal.** Do not assume example pin assignments will match the physical circuit.

## Development Roadmap

- [ ] Confirm ESP32 variant and hardware components.
- [ ] Test the ultrasonic sensor independently.
- [ ] Calibrate empty and full reservoir distances.
- [ ] Test and calibrate the soil-moisture sensor.
- [ ] Configure GPIO, ADC, and timers.
- [ ] Implement reservoir-level monitoring.
- [ ] Implement the irrigation state machine.
- [ ] Add pump control, indicators, and buzzer.
- [ ] Implement timeout, low-water, and sensor-fault protection.
- [ ] Validate register-level peripheral operations.
- [ ] Record calibration data and generate plots.
- [ ] Test the complete prototype.
- [ ] Document results, limitations, and conclusions.

## Expected Outcomes

The intended outcome is a reproducible prototype supported by documented firmware, circuit diagrams, calibrated sensor readings, verified safety behavior, numerical test results, plots, and an interpretation of performance and limitations.

These are expected outcomes, not claims that the system has already been built or tested.

## References

- [Espressif ESP32 Technical Documentation](https://www.espressif.com/en/support/documents/technical-documents)
- [Arduino ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)

## Safety Disclaimer

This is an educational prototype. Use a properly rated pump driver, suitable power supplies, and appropriate electrical protection. Never connect a pump directly to an ESP32 GPIO pin. Verify voltage levels and wiring before applying power.
