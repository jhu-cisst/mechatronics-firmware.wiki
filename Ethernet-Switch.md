## About

This page documents the Ethernet switch design for FPGA V3, which has two physical Ethernet ports
(Eth1 and Eth2), each driven by an RTL8211F PHY,
and two internal Ethernet devices, one in the Zynq ARM processor (PS) and one in the Zynq FPGA (PL).
Thus, we have implemented a 4-port Ethernet switch in the FPGA, with a GMII interface to each device
(PHY or internal device), as shown in the following figure.

![Ethernet Switch Overview](assets/Ethernet-Switch-Overview.png)
