# FPGA Counter & Display System

This project is a Verilog-based digital design for an FPGA. It features a counter system with up/down counting, clock division, ROM-based lookup, seven-segment display decoding, and integration modules suitable for real FPGA implementation and testing.

## Overview

The system includes the following main modules:

- **clock_divider**: Divides an incoming clock signal to generate a slower clock.
- **counter**: Implements an up/down counter with full and empty flags.
- **decoder_to_7seg**: Converts binary values to signals for a 7-segment display.
- **ff**: D flip-flop for synchronization.
- **rom**: Lookup table (ROM) for time values depending on counter and selector inputs.
- **counter_to_decoder**: Top-level module connecting all submodules and outputs for display.
- **Testbenches**: Each module includes a `_dut` (Device Under Test) testbench for simulation.

## Features

- **Clock Division**: Adjustable clock speed for slow operation and display.
- **Up/Down Counter**: 4-bit counter with full and empty flag outputs.
- **ROM Lookup**: Provides time values based on counter and selector states.
- **Display Decoding**: Supports 7-segment display output for counter and time.
- **FPGA Ready**: Designed for synthesis and uploading to an FPGA board.

## File Structure

- `clock_divider.v` — Clock divider module and testbench.
- `counter.v` — Up/down counter with flags and testbench.
- `counter_to_decoder.v` — Top-level integration module and testbench.
- `decoder_to_7seg.v` — 7-segment decoder and testbench.
- `ff.v` — D flip-flop and testbench.
- `rom.v` — ROM module and testbench.

## Usage

1. **Simulation**:  
   Use any Verilog simulation tool (ModelSim, Icarus Verilog, etc.) to run the `_dut` testbenches in each file to validate functionality.

2. **Synthesis & Upload**:  
   - Import all `.v` files into your FPGA toolchain (e.g., Xilinx Vivado, Intel Quartus).
   - Set `counter_to_decoder` as your top module for integrating all components.
   - Assign FPGA pins to match your board’s button and display hardware.
   - Synthesize, implement, and upload the bitstream to the FPGA.

## Notes

- Adjust clock divider values to match your FPGA's clock frequency.
- Make sure to connect the 7-segment display and buttons to the correct FPGA pins.
- This project is for educational and demonstration purposes.

## License

This project is open-source and free to use for educational purposes.
