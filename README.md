# Room Presence Detection

A doorway-crossing prototype built with an ESP32-C3 and two VL53L0X time-of-flight (ToF) distance sensors. The goal was to infer whether someone entered or left a room from the order in which they crossed two detection zones. The sensors observe the doorway, not the room itself but presence could be inferred as  N_of_people_that_entered - N_of_people_that_exited, starting from empty  = 0. This solves a real limitation of PIR sensors that only detects people in the room when they are moving, often misreading a long stationary persona (like a programmer ;) as absent and annoyingly turning off all lights in the room.

## How the finite-state machine works

The ESP32-C3 enables the sensors one at a time using their `XSHUT` lines, assigns them distinct I²C addresses, and starts continuous ranging. At startup, the firmware averages one distance reading from each sensor to establish a shared reference(so even if a box was left in a doorway the sensor could re calibrate on a shorter door frame, even better the door frame isn't needed for setting up the sensor at all). A sensor is considered active when its reading is more than **100 mm below** that reference.

| Firmware state | `DX` sensor active | `SX` sensor active | Meaning                                                                   |
| -------------- | :----------------: | :----------------: | ------------------------------------------------------------------------- |
| `EMPTY`        |         No         |         No         | Neither detection zone is active.                                         |
| `DX`           |        Yes         |         No         | Only the right-hand zone is active.                                       |
| `SX`           |         No         |        Yes         | Only the left-hand zone is active.                                        |
| `OCCUPIED`     |        Yes         |        Yes         | Both doorway zones are active. the person is in the middle of the sensor. |

### Reading the direction of travel

Read each row from left to right, recording state changes rather than repeated samples of the same state. The two single-sensor states tell you which zone was crossed first and which was cleared last.

| Candidate passage | 1. Doorway clear | 2. First zone active | 3. Both zones active | 4. Last zone active | 5. Doorway clear |
| --- | :---: | :---: | :---: | :---: | :---: |
| **`DX` → `SX`** | `EMPTY` | `DX` | `OCCUPIED` | `SX` | `EMPTY` |
| **`SX` → `DX`** | `EMPTY` | `SX` | `OCCUPIED` | `DX` | `EMPTY` |

These are ideal sequences, not guaranteed observations. Which direction counts as **entry** depends on which sensor faces the room side of the doorway. A sequence such as `EMPTY → OCCUPIED → EMPTY` gives no direction. If someone approaches a sensor and backs away (`EMPTY → DX → EMPTY`), that should not count as a completed crossing. Missing intermediate states make the result less certain and should not be treated as a confirmed crossing.

**Project status: discontinued.** The sensors and firmware worked, but the prototype could not determine passage direction reliably, especially when someone walked through quickly because the refresh rate of the sensor were too low.
## What went well

Both sensors communicated on the same I²C bus, and the firmware could initialize them separately, collect continuous distance readings, and convert those readings into doorway states. We also explored running the bus at its maximum supported speed.`Wire.setClock(400000)`  later commented out,as it was already running at maximum frequency.

## What went wrong

**The sensor took too long to produce a new reading for this application.** STMicroelectronics lists **30 ms** for the default ranging profile, **33 ms** as the typical full ranging budget and default timing parameter, and **20 ms** for its high-speed example profile. These are measurement timing budgets, not guaranteed end-to-end sample intervals for the prototype. The same datasheet specifies **400 kHz** as the maximum I²C clock. A faster bus can retrieve a completed reading sooner, but it cannot make the sensor finish its optical measurement sooner.

When someone moved quickly through the doorway, the sensors sometimes missed one or more intermediate states. In some cases, the crossing itself was not captured. Reflections could also produce misleading readings. Even with a faster I²C bus, the resulting state sequence was not consistently complete enough to infer direction.

We tried a small neural network to classify sequences with missed readings or reflection-related errors. It did not make detection reliable enough: if the sensors missed the transitions that distinguish one direction from the other, the classifier had too little evidence to recover the direction consistently.

Source: [STMicroelectronics VL53L0X datasheet](https://www.st.com/resource/en/datasheet/vl53l0x.pdf), sections 3.6.2, 3.10, 4.1, and 6.3.2.

## Alternatives we considered

- **Extend the sensing assembly:** spacing the two detection zones farther apart along the path could give the firmware more time to observe the order of activation. This was a possible improvement, not a demonstrated fix: a sufficiently fast crossing could still be missed by the ToF sensors.
- **Use continuous break beams:** two laser beams with mirrors or photoresistors on the opposite side of the doorway could detect beam interruptions without relying on ToF distance measurements. The additional power consumption, wiring, and visible hardware made this option impractical for the installation we wanted.

We discontinued the project rather than deploy a detector that could not reliably tell which way someone went.

## Repository layout

| Path | Contents |
| --- | --- |
| [`esp32C3_final/`](esp32C3_final/) | Main ESP32-C3 sketch and modules for sensing, state handling, neural-network classification, and Wi-Fi/MQTT. |
| [`fsm_fast/`](fsm_fast/) | Standalone state-machine experiment. |
| [`ai_test/`](ai_test/), [`ai_test_C3/`](ai_test_C3/), [`training_set.txt`](training_set.txt) | Neural-network experiments and training data. |
| [`dual_sensor_test/`](dual_sensor_test/), [`dual_sensor_plan_b/`](dual_sensor_plan_b/), [`sensor_test_esp32C3/`](sensor_test_esp32C3/) | Sensor tests and alternative sketches. |
| [`2_tof_arduino_uno_shiled/`](2_tof_arduino_uno_shiled/) | KiCad schematic and PCB files for an Arduino Uno shield. |
| [`home_assistant_trento/`](home_assistant_trento/) | Floor-plan assets for Home Assistant. |

## Project images

<!-- Add the project photos here after copying them into the repository. Use relative Markdown image paths so they render on GitHub. -->

## A note on credentials

I made a mistake early in this project: I hard-coded passwords and committed them to the repository. Those credentials are obsolete and no longer used. I learned better secret-management practices later. Today, I would keep secrets in a local `.env` file excluded by `.gitignore`, have the build or provisioning process supply them to the device, and commit only a `.env.example` with placeholders. Adding a file to `.gitignore` does not remove secrets that were already committed.
