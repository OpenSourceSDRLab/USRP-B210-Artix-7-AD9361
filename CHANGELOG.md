# Changelog

## v2.0 (2026-12-01)

FPGA images and projects for both versions (XC7A75T and XC7A200T), built with Vivado 2024.1. The change concentrates on the USB 3.0 interface between the FPGA and the Cypress/Infineon FX3 (GPIF II bus) so that it meets timing with margin.

### USB 3.0 (GPIF II) interface

- `lib/gpif2/gpif2_slave_fifo32.v`: the GPIF data input/output registers and the first-stage FX3 ready/watermark registers are placed in the I/O blocks (`IOB = "TRUE"`).
- `top/b200/b200.v`: the forwarded `IFCLK` is inverted by half a cycle, so that the FX3 samples data and control near the middle of the valid window instead of on the launch edge.
- `top/b200/b210.xdc`:
  - `IFCLK` is described as a generated clock of the GPIF MMCM output instead of an independent 100 MHz clock;
  - drive strength 4 mA for the GPIF data and control pins and 8 mA for `IFCLK` (previously the Vivado default of 12 mA);
  - input and output delays from the FX3 (CYUSB301X) synchronous slave FIFO timing, with a 50 ps allowance for the 1122 mil equal-length routing, and the matching setup/hold multicycle paths;
  - `DIFF_TERM TRUE` on the AD9361 main clock input `codec_main_clk_p`;
  - the two `radio_clk` BUFGMUX inputs (`codec_data_clk_p` for SISO and the BUFR output for MIMO) are declared logically exclusive.

### Other changes in `top/b200/b200.v`

- The external PPS input is inverted before it reaches the timekeeper (`pps_ext(~PPS_IN_EXT)`).
- The green clock LED (`LED_CLK_G`) now follows `pps` directly instead of its inverse.
- The front-panel GPIO block uses 8 bits (`fp_gpio`) instead of 10; `FPGA_RXD0`/`FPGA_TXD0` are no longer driven as GPIO, and `fp_gpio_in[9:8]` read as 0.

### Project

- XC7A75T version: the target device is now `xc7a75tfgg484-1` (speed grade -1, previously -2) in the project and in its IP configurations (clocking wizard, FIFO generator).
- XC7A200T version: unchanged, `xc7a200tfbg484-1`.

### Timing after implementation

| | XC7A75T | XC7A200T |
|---|---|---|
| Worst negative slack (setup) | +0.154 ns | +0.165 ns |
| Worst hold slack | +0.013 ns | +0.022 ns |
| Failing setup / hold endpoints | 0 / 0 | 0 / 0 |
| GPIF input (setup / hold slack) | +2.589 ns / +6.146 ns | +2.642 ns / +6.112 ns |
| GPIF output (setup / hold slack) | +0.154 ns / +3.664 ns | +0.165 ns / +3.694 ns |

### Release files

`USRP-B210-Artix-7-AD9361_XC7A75T_FPGA-image_v2.0.zip` and `USRP-B210-Artix-7-AD9361_XC7A200T_FPGA-image_v2.0.zip`, each with `usrp_b210_fpga.bin` (for UHD) and `b200.bit` (for loading over JTAG).

## v1.0 (2026-11-13)

First release in the OpenSourceSDRLab format: schematic, Vivado 2024.1 projects and FPGA images built 2026-06-26 for the XC7A75T and XC7A200T versions.
