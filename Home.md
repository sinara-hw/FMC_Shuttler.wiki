Shuttler is a medium-speed DAC card targeted for ion trap "dc" electrode applications.  Design goals are as follows:

- High dc precision (~18 bits, 1 LSB stable) for stable trap electrode bias.
- ~15 MHz analog bandwidth to enable fast ion transport and parametric well modulation.  Lower bit depth allowable for higher-bandwidth signals, based on noise/distortion of DAC/amplifiers in this bandwidth - ~14 bits is appropriate.  
- Enough channels in single rack-mount unit to run an ion trap with state-of-the-art electrode count (~200 electrodes).

Draft target specs:
- AD9117 DACs
- Kintex US 040 FPGA
- DDR3 x32?
