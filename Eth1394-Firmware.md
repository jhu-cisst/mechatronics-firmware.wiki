## About 
This page documents Ethernet to FireWire firmware repository. 

NOTE:
  * For modules, please what is the source file 
  * I wrote this very quickly, please add whatever you think is appropriate in this wiki page. Thanks. 

## Meta 
Firmware repositories
 * Ethernet to FireWire bridge: [repo](https://github.com/qian256/Ethernet/tree/master/HUB)
 * FPGA_QLA in Eth1394: [repo](https://github.com/jhu-cisst/mechatronics-firmware/tree/master/FPGA1394_QLA)

## Design 
System architecture:
![System architecture](assets/eth1394.PNG)

Compared with FireWire-only design, a bridge node with two fieldbus interfaces is added.

## Driver: 
Micrel KSZ8851 driver
 * [RegIO.v](https://github.com/qian256/Ethernet/blob/master/HUB/RegIO.v) provides basic "API" for reading & writing of KSZ8851 registers.
 * [Initialization.v](https://github.com/qian256/Ethernet/blob/master/HUB/Initialization.v) is called upon reset request, loading configurations into the registers.
 * [Reception.v](https://github.com/qian256/Ethernet/blob/master/HUB/Reception.v) reads the frames buffered in **RXQ**.
 * [Transmission.v](https://github.com/qian256/Ethernet/blob/master/HUB/Transmission.v) writes the frames into **TXQ**.
 * In the top module [HUB.v](https://github.com/qian256/Ethernet/blob/master/HUB/Hub.v), several **MUX**es are used according to the type of operation.

The completion of each task is indicated by a specific **trigger**, which will drive the finite state machine (**FSM**) in top module.

## FireWire 
The [FireWire.v](https://github.com/qian256/Ethernet/blob/master/HUB/FireWire.v) module in the bridge firmware is different from that of QLA boards.

It has to accomplish several tasks:
 * transmit PC request
 * transmit broadcast read(BC) request
 * receive ACK for PC request
 * receive ACK for BC request
 * receive response for PC request
 * receive response for BC request

The completion of each task is indicated by a specific **trigger**, which will drive the finite state machine (**FSM**) in top module.

In QLA board, the FireWire module reacts to the particular frame received. However, in bridge, the FireWire module is called to perform a **given** task (according to the FSM). We can do this because the bridge acts as a "**commander**" for other nodes on the FireWire bus.

## Data processing 
Invalid Ethernet frames from PC are filtered out in the [Reception.v](https://github.com/qian256/Ethernet/blob/master/HUB/Reception.v) module. The criteria used here is the **Ethernet header**.

Valid Ethernet header looks like this:
 * Normal frames

<table>
<thead>
<tr>
<th>Destination MAC</th>
<th colspan="2">Source MAC</th>
<th>Ethertype</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>4 bytes</td>
<td>2 bytes</td>
<td>2 bytes</td>
</tr>
<tr>
<td>"PC>HUB"</td>
<td>"LCSR"</td>
<td><i>FW frame length</i></td>
<td>Don't care</td>
</tr>
</tbody>
</table>
 

 * num_of_node synchronization frame
 
<table>
<thead>
<tr>
<th>Dest MAC</th>
<th colspan="4">Source MAC</th>
<th>Ethertype</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>4 bytes</td>
<td>4 bits</td>
<td>1 bit</td>
<td>11 bits</td>
<td>2 bytes</td>
</tr>
<tr>
<td>"PC>HUB"</td>
<td>"LCSR"</td>
<td><i>num</i></td>
<td>1</td>
<td>Don't care</td>
<td>Don't care</td>
</tr>
</tbody>
</table>

The sanity check for frames transmitted to PC is done in software.


## Revision Log

| Date       | Author     | Comment          |
|------------|------------|------------------|
| 2014-10-11 | Zihan Chen | Outline          |
| 2014-10-14 | Long Qian  | More details     |