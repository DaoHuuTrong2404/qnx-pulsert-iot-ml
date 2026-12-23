# QNX-PulseRT — QNX Global Hackathon 2026

[![CI](https://github.com/DaoHuuTrong2404/qnx-pulsert-iot-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/DaoHuuTrong2404/qnx-pulsert-iot-ml/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](CMakeLists.txt)
[![Release](https://img.shields.io/github/v/release/DaoHuuTrong2404/qnx-pulsert-iot-ml)](https://github.com/DaoHuuTrong2404/qnx-pulsert-iot-ml/releases/tag/v1.0.0)
[![Live RTA Workstation](https://img.shields.io/badge/Live-RTA%20Workstation-00b894)](https://daohuutrong2404.github.io/qnx-pulsert-iot-ml/)

A host workstation for testing fixed-point TinyML behavior and analyzing scheduling for a QNX 8.0-targeted telemetry pipeline. The browser demo and timing outputs are **host simulations**. The repository includes a separate native Neutrino IPC path, **not runtime-verified on QNX hardware here**.

## Quick Start (Linux / POSIX Host)

```bash
git clone https://github.com/DaoHuuTrong2404/qnx-pulsert-iot-ml.git
cd qnx-pulsert-iot-ml
make host
./ml_inference_server_sim
./sensor_ingest_sim
python3 verify_qnx_scheduler.py
node --test tests/verify_qnx_js_parity.mjs
```

[Live RTA Workstation](https://daohuutrong2404.github.io/qnx-pulsert-iot-ml/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Devpost](https://devpost.com/software/qnx-pulsert)

## Architecture Overview

1. **Zero-Allocation Telemetry Protocol (`src/qnx/telemetry_protocol.hpp`)**:
   - Fixed binary IPC packet (`SensorFrameMsg`, `AnomalyReplyMsg`) with CRC-16 CCITT integrity verification and exact Q1.15 integer MLP weights (`W1`, `B1`, `W2`, `B2` — zero runtime `malloc` or floating-point operations inside the hot inference loop).
2. **Exact Fixed-Point RTA Auditor (`src/qnx/rta_auditor.hpp`)**:
   - Evaluates CPU utilization `U`, Liu-Layland bound, and exact fixed-point worst-case response times `R_i` accounting for QNX Priority Inheritance blocking (`B_i = 45 us` across higher/intermediate tasks).
   - Nominal 3-task set (`sensor_ingest_fifo` Prio 40 `C=220us, T=2000us`; `qnx_ml_infer_srv` Prio 30 `C=380us, T=2000us`; `aps_telemetry_log` Prio 12 `C=950us, T=10000us`) yields:
     - `U = 0.3950 <= LL = 0.7798`
     - Modeled response times from RTA: `R = [265, 645, 1550] us` (`0` deadline misses).
3. **Neutrino Server & Ingest Client (`src/qnx/ml_inference_server.cpp`, `src/qnx/sensor_ingest.cpp`)**:
   - Conditional `#ifdef __QNXNTO__` paths invoke real QNX Neutrino `ChannelCreate`, `ConnectAttach`, `MsgSend`, `MsgReceive`, `MsgReply`, and `sched_setscheduler(..., SCHED_FIFO, ...)` calls, with a portable POSIX fallback stub for cross-host dry runs.
4. **Interactive QNX RTOS Simulator (`docs/index.html`)**:
   - Live 2.5 ms `SCHED_FIFO` + Priority Inheritance Gantt canvas, real-time Q15 TinyML telemetry waveform, interactive WCET/mutex blocking sliders, and exact 1-microsecond hyperperiod simulator.

## Reproduce on a Linux host

Prerequisites: GNU Make, g++ with C++17, Python 3 and Node.js. From the repository root:

```bash
make host
./sensor_ingest_sim
python3 verify_qnx_scheduler.py
node tests/verify_qnx_js_parity.mjs
```

The nominal model yields 265, 645 and 1,550 µs. Inference has a modeled execution budget of 380 µs and a 2,000 µs deadline. These are not target-hardware timing measurements. The tests also exercise a modeled overload and compare the fixed-point classifier against a floating-point reference.

[Open the browser workstation](https://daohuutrong2404.github.io/qnx-pulsert-iot-ml/) or open `docs/index.html` locally.

## Native QNX target (not runtime-verified)

The Makefile contains an x86_64 target for QNX SDP 8.0 and a QEMU x86_64 guest. In an SDK-configured shell, run `make TARGET=x86_64` to invoke the SDP qcc driver with the `gcc_ntox86_64` variant. The target binary names are `ml_inference_server` and `sensor_ingest`. The host demo does not execute their Neutrino IPC path.

[Devpost submission](https://devpost.com/software/qnx-pulsert) · [MIT license](LICENSE)
