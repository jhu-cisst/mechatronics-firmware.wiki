## About
This is the firmware, written in Verilog, for the Spartan 6 FPGA on the FPGA1394 board. It can be compiled with the Xilinx ISE software. Note that the latest Xilinx software, Vivado Design Suite, does not support the Spartan 6.

See http://jhu-cisst.github.io/mechatronics/ for board details.

See https://github.com/jhu-cisst/mechatronics-software/wiki for information about the C++ library (Amp1394) that provides the PC interface to the firmware. In particular, see the [Interface Specification (packet formats)](https://github.com/jhu-cisst/mechatronics-software/wiki/Interface-Specification).

This wiki is also a git repository and can be cloned as follows:

```
git clone https://github.com/jhu-cisst/mechatronics-firmware.wiki.git
```

This is the easiest way to add images, which are stored in the _assets_ directory. Note that the source files (e.g., Powerpoint) for some images are included.

## List of branches
* **master**: master branch
* **feature-digital-control**: digital control on the FPGA, for QLA boards modified as described [here](https://github.com/jhu-cisst/QLA/wiki/Digital-Control-of-Motor-Current)
* **diagnostic**: **OBSOLETE**; diagnostic firmware, where the DAC output is controlled by the rotary switch  

## Files 
* **Generated**: generated .mcs files for programming
* **Simulation**: test bed file + old .do file
* **Verilog**: verilog for all modules 
* **Chipscope**: chipscope project for debug purpose
   * some data bus and names 
* **ipcore_dir**: generated ip cores 
* **FPGA1394_QLA.ipf, FPGA1394Eth_QLA.ipf**: download file (Xilinx iMPACT)
* **FPGA1394_QLA.xise, FPGA1394Eth_QLA.xise**: project file  (Xilinx ISE)


## Documentation

### How-to and Release Notes
* [How to install Xilinx ISE on Linux](wiki/Install-Xilinx-ISE)
* [Build instructions](wiki/FPGA-Build-Instructions)
* [FPGA Debug: ChipScope](wiki/FPGA-ChipScope)
* [How to program the FPGA controller board](wiki/FPGA-Program)
* [FPGA firmware release notes](wiki/FPGA-Firmware-Release-Notes)

### Firmware Documentation
* [Timing Diagrams](wiki/Timing-Diagrams)
* [FPGA Module Block Diagram](wiki/FPGA-Module-Diagram)
* [FPGA Broadcast Firmware](wiki/FPGA-Broadcast-Firmware)
* [Ethernet Interface Design](wiki/Ethernet-Interface)
* [Ethernet Packet Format](wiki/Ethernet-Packet-Format)

## Reference
* List of Xilinx file suffixes: 
   * http://tinyurl.com/nbqhuna
