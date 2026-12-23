# Contributing to QNX-PulseRT

Thank you for your interest in contributing to **QNX-PulseRT**.

## Scope & Honesty Guidelines

- Keep host simulation claims clearly separated from native QNX SDP 8.0 / Neutrino hardware measurements.
- If you submit target-hardware timings (e.g., Raspberry Pi 5 `aarch64le` or QEMU `x86_64`), include the exact QNX SDP version, compiler flags, hardware specs, and reproducible command output.
- Changes to Q1.15 weights (`W1`, `B1`, `W2`, `B2`) or RTA parameters must remain synchronized across:
  1. `src/qnx/telemetry_protocol.hpp` and `src/qnx/rta_auditor.hpp`
  2. `verify_qnx_scheduler.py`
  3. `docs/index.html` and `tests/verify_qnx_js_parity.mjs`

## Local Verification (Linux / POSIX Host)

Before opening a pull request, run:

```bash
make host
./ml_inference_server_sim
./sensor_ingest_sim
cmake -S . -B build -DQNX_POSIX_HOST_SIM=ON && cmake --build build
python3 verify_qnx_scheduler.py
node --test tests/verify_qnx_js_parity.mjs
```

## Submitting Changes

1. Fork the repository and create a focused branch from `main`.
2. Make minimal, well-scoped edits following existing C++17 (`-Wall -Wextra`), Python 3, and ES module conventions.
3. Ensure GitHub Actions CI passes on your pull request.
4. Explain what you tested — and explicitly call out anything not runtime-verified on native QNX target hardware.

## Code of Conduct

By participating in this project, you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md).
