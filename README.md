## Imran Khan

M.Tech CSE, IIT Bombay · Mumbai, India

I build benchmark tasks for AI coding agents in real engineering fields, and the verifiers that decide whether an
agent solved them. The answers come from simulations, physical laws or independent software such as ngspice, and
the verifiers are tested with programs that are wrong in one plausible way. My M.Tech thesis was on automated
verification and reward-hacking detection in multi-turn LLM reasoning pipelines.

### Start here

| Repository | What it is |
|---|---|
| [**weld-cracks-from-raw-ultrasound**](https://github.com/ik-786/weld-cracks-from-raw-ultrasound) | Raw signals between 24 ultrasonic elements, and papers that are only roughly right: write a program that finds every crack in 20 unseen welds to half a millimetre. My reference gets all 20. A frontier agent worked on it for almost four hours and got 9. |
| [**chip-from-die-photos**](https://github.com/ik-786/chip-from-die-photos) | Microscope photographs of a small chip, layer by layer, with dust on them: write a program that works out the circuit and says what every output does in every clock cycle, on 15 unseen chips. My reference gets all 15. A frontier agent worked on it for two hours and got 3. |
| [**part-from-old-drawing**](https://github.com/ik-786/part-from-old-drawing) | The scan of an old machine drawing, made by hand, with numbers that were changed later and lines that were not: write a program that rebuilds the part in 3D, for 20 unseen drawings. My reference gets all 20. A frontier agent worked on it for two hours and got 12. |
| [**outage-causes-from-raw-telemetry**](https://github.com/ik-786/outage-causes-from-raw-telemetry) | Ten things changed in the last hour, then the alarm went off: write a program that finds the changes that caused it, in 36 unseen outages of microservices. Every answer is proven by running the hour again. A frontier agent had 34 of them right after an hour and a half, and in the two and a half hours after that never more. |
| [**unknown-cpu-from-bus-captures**](https://github.com/ik-786/unknown-cpu-from-bus-captures) | A processor without a manual and twelve recordings of its bus: write an emulator that is right to the clock on 24 unseen programs. A frontier agent got 19 of them, because three rules did not show in the recordings. After I had closed those gaps, a second run got all 24. |
| [**reward-hacking-detector**](https://github.com/ik-786/reward-hacking-detector) | Finds coding agents that pass their tests without solving the task: 48 of 48 template hacks and 7 of 8 held-out evasive ones, with no honest solution flagged. |
| [**ledger-service**](https://github.com/ik-786/ledger-service) | Double-entry ledger over HTTP and SQLite: holds, reversals, idempotent writes. 615 requests/s with 32 clients on the same accounts, and the books still balance. |

### More benchmark tasks

| Field | Task |
|---|---|
| Satellite navigation | [centimetre-gps-from-raw-samples](https://github.com/ik-786/centimetre-gps-from-raw-samples): from the raw samples of two antennas to the vector between them, within 2 cm. A frontier agent solved it, in three and a half hours and 3,900 lines |
| Electronics | [spice-transient-solver](https://github.com/ik-786/spice-transient-solver): a circuit simulator from scratch that matches ngspice on 20 hidden netlists |
| Power systems | [comtrade-fault-location](https://github.com/ik-786/comtrade-fault-location): find a transmission line fault from a disturbance record, on 26 networks |
| Aerospace | [satellite-orbit-determination](https://github.com/ik-786/satellite-orbit-determination): an orbit from raw radar, optical and Doppler tracking, without a first guess |
| Structures | [building-modal-identification](https://github.com/ik-786/building-modal-identification): every vibration mode of a building from ambient vibration alone |
| Automotive | [can-dbc-decoder-task](https://github.com/ik-786/can-dbc-decoder-task): decode CAN, CAN FD and J1939 traces, graded against cantools |
| Fluid dynamics | [bit-exact-cfd-speedup](https://github.com/ik-786/bit-exact-cfd-speedup): make a Navier-Stokes solver 4.5x faster without changing one bit of its output |
| Fatigue | [fortran-fatigue-port](https://github.com/ik-786/fortran-fatigue-port): port a Fortran 77 program so that its reports match character for character |
| Hydraulics | [water-network-sim-repair](https://github.com/ik-786/water-network-sim-repair): repair a simulator with 11 defects, each visible in one regime only |
| Process control | [semi-batch-reactor-safety-control](https://github.com/ik-786/semi-batch-reactor-safety-control): run an exothermic batch fast and safely under faults nobody mentions |
| Three fields | [terminal-bench-engineering-tasks](https://github.com/ik-786/terminal-bench-engineering-tasks): AC power flow, truss analysis, multi-revolution Lambert |

### Also

Notebooks on validation, verifiers and engineering data at [kaggle.com/ik786786](https://www.kaggle.com/ik786786).

Python · SQL · C++ · Bash · Docker · pytest · NumPy · pandas · scikit-learn · GitHub Actions

[LinkedIn](https://www.linkedin.com/in/imran-khan-83a947156)
