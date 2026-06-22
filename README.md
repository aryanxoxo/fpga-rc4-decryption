# RC4 Decryption Circuit with Modular FSM Design

> Public archive note: this repository is a portfolio/demo-safe version prepared from private working repositories/materials; sensitive details, credentials, raw logs, and proprietary context are intentionally omitted.

Source archive for a Verilog/VHDL RC4 decryption circuit targeting the DE1-SoC FPGA workflow. The project separates memory blocks, key-search control logic, display decoding, and a top-level integration used to test encrypted message recovery.

## What is included

- `rtl/` - top-level RC4 design, modular key-search FSM, memory IP wrappers, message initialization file, display decoder, Quartus project files, and timing constraints.
- `sim/` - ModelSim testbenches for datapath and FSM-level validation.
- `data/secret_messages/` - message fixtures used by the design flow.
- `docs/` - project documentation PDFs.

## Hardware and tools

- Terasic DE1-SoC / Cyclone V style FPGA board
- Intel Quartus Prime
- ModelSim / Questa
- Verilog/SystemVerilog and VHDL memory/IP components

## Suggested build path

1. Open `rtl/rc4.qpf` in Quartus.
2. Confirm memory initialization with `rtl/message.mif` or one of the fixtures in `data/secret_messages/`.
3. Compile the top-level `simple_rc_solution`.
4. Run the testbenches in `sim/` to validate datapath and key-search behavior.
5. Program hardware after simulation and timing review.

This repository is source-focused: HDL, memory/IP wrappers, simulation assets, documentation, and test evidence are included; build artifacts, reports, bitstreams, and simulator caches are excluded.
