# FPGA Design

This page documents the new FPGA architecture, which is a modular design that supports different versions of FPGA board (V1, V2, V3) and different companion boards (QLA, DQLA, DRAC). There is also a BCFG configuration, which corresponds to an FPGA connected to a (yet to be identified) companion board or no board. The basic architecture was introduced in Firmware Rev 8, but further design improvements have been made since that release.

Following is the top-level architecture:

<img src="assets/FPGA-TopLevel.png" alt="FPGA Top Level Design" width="950" height="620"> 

The **FPGA Comm** module encapsulates the functionality associated with the FPGA board (V1, V2, V3). All versions contain a Firewire (Fw) interface. V2 and V3 include Ethernet ports -- one port for V2 and two ports for V3. V1 and V2 include a configuration PROM that stores the FPGA firmware. For V3, this is provided by a MicroSD card on the processor (PS) side of the Zynq, which is not shown.
