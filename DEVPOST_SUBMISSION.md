# QNX-PulseRT — Devpost submission summary

**Category:** Developer Tooling & Host Tools.

QNX-PulseRT is a browser workstation and host verification suite for a QNX 8.0-targeted fixed-point TinyML telemetry pipeline. It compares analytical fixed-priority timing results with a 1 µs-step simulation and lets reviewers replay faults and overload. The project includes QNX Neutrino IPC client/server source, but the demo shows host simulation, not native execution.

The nominal model yields response times of 265, 645 and 1,550 µs. The inference execution budget is 380 µs, with a modeled response time of 645 µs against a 2,000 µs deadline. These values are not hardware measurements.

- [Current Devpost entry](https://devpost.com/software/qnx-pulsert)
- [Browser workstation](https://daohuutrong2404.github.io/qnx-pulsert-iot-ml/)
- [Build and verification instructions](README.md#reproduce-on-a-linux-host)
