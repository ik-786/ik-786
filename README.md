## Imran Khan

M.Tech CSE, IIT Bombay · Mumbai, India

I build evaluation tooling for AI coding agents: benchmark tasks with hidden tests, verifiers that check
the physics instead of comparing against stored answers, and detectors for agents that pass their tests
without solving the task. My M.Tech thesis was on automated verification and reward-hacking detection in
multi-turn LLM reasoning pipelines, with Docker-based execution environments. I also build backend
services where correctness matters more than features.

### Featured work

| Repository | What it is |
|---|---|
| [**reward-hacking-detector**](https://github.com/ik-786/reward-hacking-detector) | Static, differential and trajectory checks that flag coding agents gaming their tests. Catches 48 of 48 template hacks and 7 of 8 held-out evasive hacks without flagging any honest solution. Pure Python, CI on 3 versions. |
| [**ledger-service**](https://github.com/ik-786/ledger-service) | Double-entry ledger HTTP service: transfers, card-style holds, reversals and idempotent writes on SQLite. Concurrency, model-based and audit tests; 615 requests/s at p99 71 ms with 32 clients fighting over the same accounts, and the books still balance. |
| [**terminal-bench-engineering-tasks**](https://github.com/ik-786/terminal-bench-engineering-tasks) | Terminal-Bench / Harbor tasks from electrical, civil and aerospace engineering: AC power flow, truss analysis and multi-revolution Lambert. The verifiers check the governing equations, and all 19 deliberately wrong solutions score 0. |
| [**water-network-sim-repair**](https://github.com/ik-786/water-network-sim-repair) | Terminal-Bench debugging task in hydraulics: repair a 900-line water network simulator (pumps on drives, PRVs, tanks, controls) with 11 planted defects, each visible only in one regime. A physics checker grades 11 hidden networks; leaving any single defect in place scores 0. |
| [**fortran-fatigue-port**](https://github.com/ik-786/fortran-fatigue-port) | Terminal-Bench legacy-migration task in mechanical fatigue: port a 1990s Fortran 77 rainflow / S-N / Miner program to Python so its certified reports match character for character. Single precision, implicit typing, card-format input, NINT, integer overflow; 11 plausible wrong ports all score 0. |
| [**bit-exact-cfd-speedup**](https://github.com/ik-786/bit-exact-cfd-speedup) | Terminal-Bench performance task in CFD: make a pure-Python Navier-Stokes solver at least 4.5x faster while its output stays bit-identical. Needs a wavefront (anti-diagonal) SOR sweep and libm-exact squares and sums; 8 plausible wrong solvers, including an exact but too-slow one, all score 0. |
| [**can-dbc-decoder-task**](https://github.com/ik-786/can-dbc-decoder-task) | Terminal-Bench task in automotive electronics: decode CAN, CAN FD and J1939 traces from a DBC file with the standard library only (Motorola bit order, multiplexing, PGN matching, floats). Graded against cantools as independent ground truth; 11 plausible wrong decoders all score 0. |
| [**building-modal-identification**](https://github.com/ik-786/building-modal-identification) | Terminal-Bench task in structural engineering: identify every vibration mode of a building (frequency, damping, shape) from ambient vibration alone, with numpy only. Closely spaced modes, running machines and spurious poles; graded against the exact modes of buildings simulated at grading time. An FDD baseline and 7 plausible wrong identifiers all score 0. |
| [**satellite-orbit-determination**](https://github.com/ik-786/satellite-orbit-determination) | Terminal-Bench task in aerospace engineering: determine a satellite's orbit from raw radar, optical and Doppler tracking with no first guess (LEO, MEO, GEO, Molniya, GTO), with J2, light time and unmarked gross errors, then predict it up to 3 days ahead with numpy only. 11 plausible wrong programs all score 0. |
| [**semi-batch-reactor-safety-control**](https://github.com/ik-786/semi-batch-reactor-safety-control) | Terminal-Bench task in chemical process control: finish an exothermic semi-batch reaction as fast as possible without crossing the safety limit, under faults the agent is not told about. |

### Kaggle

14 public notebooks and one dataset at [kaggle.com/ik786786](https://www.kaggle.com/ik786786), mostly on how
strong hidden tests and graders are: mutation testing, metamorphic tests, answer tolerance, and engineering
questions with independently checked answers.

### Tools

Python · SQL · C++ · Bash · Docker · SQLite · pytest · NumPy · pandas · scikit-learn

### Contact

[LinkedIn](https://www.linkedin.com/in/imran-khan-83a947156)
