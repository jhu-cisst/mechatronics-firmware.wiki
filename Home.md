## About
This is the firmware, written in Verilog, for the Spartan 6 FPGA on the FPGA1394 board. It can be compiled with the Xilinx ISE software. Note that the latest Xilinx software, Vivado Design Suite, does not support the Spartan 6.

See http://jhu-cisst.github.io/mechatronics/ for board details.

See https://github.com/jhu-cisst/mechatronics-software/wiki for information about the C++ library (Amp1394) that provides the PC interface to the firmware. In particular, see the [Interface Specification (packet formats)](https://github.com/jhu-cisst/mechatronics-software/wiki/InterfaceSpec).

This wiki is also a git repository and can be cloned as follows:

```
git clone https://github.com/jhu-cisst/mechatronics-firmware.wiki.git
```

This is the easiest way to add images, which are stored in the _assets_ directory. Note that the source files (e.g., Powerpoint) for some images are included.

## List of branches
* **master**: master branch
* **diagnostic**: **OBSOLETE**; diagnostic firmware, where the DAC output is controlled by the rotary switch  

## Files 
* **Generated**: generated .mcs file for programming
* **Simulation**: test bed file + old .do file
* **Verilog**: verilog for all modules 
* **Chipscope**: chipscope project for debug purpose
   * some data bus and names 
* **ipcore_dir**: generated ip cores 
* **FPGA1394_QLA.ipf**: download file (Xilinx iMPACT) 
* **FPGA1394_QLA.xise**: project file  (Xilinx ISE)


## Documentation
#### How-to and Release Notes
* [How to install Xilinx ISE on Linux](wiki/Install-Xilinx-ISE)
* [Build instructions](wiki/FPGA-Build-Instructions)
* [FPGA Debug: ChipScope](wiki/FPGA-ChipScope)
* [How to program the FPGA controller board](wiki/FPGA-Program)
* [FPGA Broadcast Firmware](wiki/FPGA-Broadcast-Firmware)
* [FPGA firmware release notes](wiki/FPGA-Firmware-Release-Notes)

#### Firmware Doc
* [Timing Diagrams](wiki/Timing-Diagrams)
* [FPGA Module Block Diagram](wiki/FPGA-Module-Diagram)

#### Ethernet-to-FireWire (Experimental)

This was previously called `Eth1394`, but that has been dropped to avoid confusion with an earlier [eth1394 protocol](https://ieee1394.wiki.kernel.org/index.php/Eth1394) for IP over FireWire, which was later superseded by [RFC2734](https://tools.ietf.org/html/rfc2734). We are doing the opposite, which is to send FireWire packets over Ethernet (i.e., within an Ethernet IP frame).

Motivations for creating an Ethernet interface include:
1. Ethernet connectors are more prevalent in modern computers
2. The FireWire interface relies on `libraw1394`, which is only available on Linux
3. The Ethernet interface would be compatible with other platforms, such as Simulink Real-Time (previously called Matlab xPC)
4. Modern real-time Linux kernels (e.g., Xenomai) support a real-time Ethernet driver (RTnet), but not a real-time FireWire driver

Design details:
* [Ethernet Interface Design](wiki/Ethernet-Interface)
* [Ethernet Packet Format](wiki/Ethernet-Packet-Format)

## Reference
* List of Xilinx file suffixes: 
   * http://tinyurl.com/nbqhuna
