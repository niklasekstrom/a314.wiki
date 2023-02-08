A314-500 v1.2 added a JTAG connection that makes it possible to program the FPGA from the Raspberry Pi. A314-600 has this JTAG connection also.

Follow these steps to program from the Pi:

- Install openocd: `sudo apt update`, `sudo apt install openocd`.
- Download and unzip bitstream files: `wget https://github.com/niklasekstrom/a314/releases/download/v1.0/bitstreams.zip`, `unzip bitstreams.zip`.
- Choose the right bitstream file for your board, they are described on the releases page. If you have an A314-500 v1.2 board then use a314-500.svf.
- In the [HDL](https://github.com/niklasekstrom/a314/tree/master/HDL) directory there's a file [openocd_a314.cfg](https://github.com/niklasekstrom/a314/tree/master/HDL/openocd_a314.cfg). `wget https://github.com/niklasekstrom/a314/raw/master/HDL/openocd_a314.cfg`
- On [line 25](https://github.com/niklasekstrom/a314/blob/master/HDL/openocd_a314.cfg#L25) write the bitstream file you are using.
- Run openocd as `sudo openocd -f openocd_a314.cfg` (make sure the config file and the bitstream file is in your path).
