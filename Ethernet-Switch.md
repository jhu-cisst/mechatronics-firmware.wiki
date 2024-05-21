## About

This page documents the Ethernet switch design for FPGA V3, which has two physical Ethernet ports
(Eth1 and Eth2), each driven by an RTL8211F PHY,
and two internal Ethernet devices, one in the Zynq ARM processor (PS) and a real-time device (RT)
in the Zynq FPGA.
Thus, we have implemented a 4-port Ethernet switch in the FPGA, with a GMII interface to each device
(PHY or internal device), as shown in the following figure.

![Ethernet Switch Overview](assets/Ethernet-Switch-Overview.png)

## GMII Interface

The following figure documents the high-level GMII connections between the external devices (via PHY)
and the internal devices (PS and RT). Note that the Rx and Tx lines are swapped when connecting the
internal devices to the Ethernet switch.

![Ethernet Switch GMII Interface](assets/Ethernet-Switch-GMII.png)
