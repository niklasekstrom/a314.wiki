A314-500 v1.2 added a JTAG connection that makes it possible to program the FPGA from the Raspberry Pi. A314-600 has this JTAG connection also.

Follow these steps to program from the Pi:

- Install openocd: `sudo apt update`, `sudo apt install openocd`.
- Download and unzip bitstream files: `wget https://github.com/niklasekstrom/a314/releases/download/v1.0/bitstreams.zip`, `unzip bitstreams.zip`.
- Choose the right bitstream file for your board, they are described on the releases page. If you have an A314-500 v1.2 board then use a314-500.svf.
- Download the [openocd_a314.cfg](https://github.com/niklasekstrom/a314/tree/main/HDL/openocd_a314.cfg) configuration file: `wget https://github.com/niklasekstrom/a314/raw/main/HDL/openocd_a314.cfg`
- Edit [line 25](https://github.com/niklasekstrom/a314/blob/main/HDL/openocd_a314.cfg#L25C5-L25C17) by writing the bitstream file you are using.
- Run openocd as `sudo openocd -f openocd_a314.cfg` (make sure the config file and the bitstream file is in your path).
