# FPGA Design

This page documents the new FPGA architecture, which is a modular design that supports different versions of FPGA board (V1, V2, V3) and different companion boards (QLA, DQLA, DRAC). There is also a BCFG configuration, which corresponds to an FPGA connected to a (yet to be identified) companion board or no board. The basic architecture was introduced in Firmware Rev 8, but further design improvements have been made since that release.

## Top Level View

Following is the top-level architecture:

<img src="assets/FPGA-TopLevel.png" alt="FPGA Top Level Design" width="500"> 

The upper block (**FPGA I/O**) represents the physical I/O pins in the FPGA design. These I/O are assigned to either the **FPGA Comm** module (Fw, Eth, Prom) or to the **Board** module (IO1, IO2). The `ID` inputs indicate the rotary switch setting (0-F) and are provided to both modules. The FPGA I/O also includes an external clock (`CLK`, which varies between different FPGA versions) and an `LED` output. In addition to the external clock, the Firewire interface also includes `clk1394`, which is the Firewire clock (49.152 MHz) and is used to generate the `sysclk` that serves as the primary clock.

The **FPGA Comm** module encapsulates the functionality associated with the FPGA board (V1, V2, V3). All versions contain a Firewire (Fw) interface. V2 and V3 include Ethernet ports -- one port for V2 and two ports for V3. V1 and V2 include a configuration PROM that stores the FPGA firmware. For V3, this is provided by a MicroSD card on the processor (PS) side of the Zynq, which is not shown.

The **Board** module implements the functionality provided by the companion board (QLA, DQLA, DRAC). The external I/O is provided via two bi-directional busses, IO1 and IO2.  For FPGA V1 and V2, IO1 has 32 signals (`IO1[1:32]`) and IO2 has 38 signals (`IO2[1:38]`). For FPGA V3, IO1 has 34 signals (`IO1[0:33]`) and IO2 has 40 signals (`IO2[0:39]`).

## FPGA Comm to Board Interface

The following signals are connected between **FPGA Comm** and **Board**:

* Read Bus
  * `reg_raddr`: 16-bit read address bus, output from **FPGA Comm**
  * `reg_rdata`: 32-bit read data bus, output from **Board**
  * `req_blk_rt_rd`: signal to indicate that real-time block read about to start, output from **FPGA Comm** when it latches `timestamp`
  * `blk_rt_rd`: signal to indicate that real-time block read in process, output from **FPGA Comm**
* Write Bus
  * `reg_waddr`: 16-bit write address bus, output from **FPGA Comm**
  * `reg_wdata`: 32-bit write data bus, output from **FPGA Comm**
  * `reg_wen`: signal to indicate that write data is valid, output from **FPGA Comm**
  * `blk_wstart`: signal to indicate start of block write, output from **FPGA Comm**
  * `blk_wen`: signal to indicate end of block (or quadlet) write, output from **FPGA Comm**
* Timestamp
  * `timestamp`: 32-bit timestamp, output from **Board**
* Watchdog:
  * `wdog_timeout`: signal to indicate that watchdog has tripped, output from **FPGA Comm**
  * `wdog_clear`: signal to reset watchdog, output from **Board**
  * `wdog_period_led`: signal to indicate whether LED should display watchdog status, output from **FPGA Comm**
  * `wdog_period_status`: watchdog state (3-bit value), output from **FPGA Comm**
