### About 
This page documents the data format used in Ethernet to FireWire project. This was originally developed for a dedicated Ethernet-to-Firewire bridge board, but is now being revised so that any FPGA board can act both as a controller board and as a bridge.

Terminology: 
* **PC**: control computer 
* **Bridge**: Ethernet to FireWire FPGA bridge board
* **FPGA**: JHU FPGA1394_QLA controller board
* **BC**: Broadcast transfer

### Basic
Since Ethernet communication is point-to-point, **raw Ethernet** is used to simplify data processing, and minimize overhead. See below for information about a UDP iplementation.

The basic raw Ethernet frame looks like this:

| Dest MAC | Source MAC | Ethertype | Data     | Checksum |
|----------|------------|-----------|----------|----------|
| 6 bytes  | 6 bytes    | 2 bytes   | Variable | 4 bytes  |

### Format (This section is obsolete)
#### PC to Bridge
Two kinds of frames travel from PC to Bridge: **Normal frames**, **<i>num_of_node</i> synchronization frame**.

Specific Ethernet headers are required to pass sanity check.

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

**Data** part should be a valid and complete FireWire frame. After sanity check, the **Data** part (without padding) will be sent out as a whole to the FireWire bus.

#### Bridge to PC
Two frames travel from Bridge to PC in our design: **response for PC request**, **response for BC request**.
Specific Ethernet header is also needed to pass sanity check at software side.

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
<td>2 bits</td>
<td>1 bit</td>
<td>13 bits</td>
<td>2 bytes</td>
</tr>
<tr>
<td>"HUB>PC"</td>
<td>"LCSR"</td>
<td>2'b00</td>
<td><i>transType</i></td>
<td><i>packetLen</i></td>
<td>Don't care</td>
</tr>
</tbody>
</table>

_transType_ of **PC_RESP** is 1; _transType_ of **BC_RESP** is 0.
_packetLen_ is the length of **Data** part in byte.
Checksum for Ethernet is generated automatically.

#### Example 

For a **quadlet read** command initiated by PC, the **FireWire frame** is first generated on PC according to IEEE1394 specifications, Ethernet header and checksum are created following that.

The Ethernet frame looks like this:

<table>
<thead>
<tr>
<th>Dest MAC</th>
<th colspan="2">Source MAC</th>
<th>Ethertype</th>
<th>Data</th>
<th>Checksum</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>4 bytes</td>
<td>2 bytes</td>
<td>2 bytes</td>
<td>16 bytes</td>
<td>4 bytes</td>
</tr>
<tr>
<td>"PC>HUB"</td>
<td>"LCSR"</td>
<td>16'h0010</td>
<td>16'h0801</td>
<td><strong>FW frame</strong></td>
<td>CRC32</td>
</tr>
</tbody>
</table>

After receiving response for the quadlet read command, the Bridge constructs an Ethernet frame based on the response as this (the length for a quadlet read response is 20 bytes):

<table>
<thead>
<tr>
<th>Dest MAC</th>
<th colspan="3">Source MAC</th>
<th>Ethertype</th>
<th>Data</th>
<th>Checksum</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>4 bytes</td>
<td>3 bits</td>
<td>13 bits</td>
<td>2 bytes</td>
<td>20 bytes</td>
<td>4 bytes</td>
</tr>
<tr>
<td>"HUB>PC"</td>
<td>"LCSR"</td>
<td>3'b001</td>
<td>Don't care</td>
<td><i>packetLen</i></td>
<td><strong>FW frame</strong></td>
<td>CRC32</td>
</tr>
</tbody>
</table>

The **Data** part is the same as the FireWire response sent from QLA to Brigde.

### UDP Implementation

A UDP implementation requires a UDP packet, inside an IP packet, which is inside the raw Ethernet frame. In this case, the EtherType is set to 0x0800 for IPv4.

Rather than supporting DHCP, BOOTP, or the (obsolete) IARP, we plan to hard-code the IP addresses, using the rotary switch to define the least-significant bits. We may still need ARP so that the host can find the mapping between an IP address and the corresponding MAC address.

Simple approach can use "ARP Stuffing":
* `arp -s <IP_ADDR> FA-61-0E-13-94-NN`  or `arp -s <HOSTNAME> FA-61-0E-13-94-NN`
  * The above MAC address uses the CID issued to LCSR, with NN being the board number
  * Can specify `temp` flag to make entry temporary

### Reference 
* FireWire [Broadcast frame format](https://github.com/jhu-cisst/mechatronics-firmware/wiki/FPGA-Broadcast-Firmware)

### Revision Log

| Date       | Author     | Comment          |
|------------|------------|------------------|
| 2014-10-11 | Zihan Chen | Outline          |
| 2014-10-14 | Long Qian  | More details     |
| 2016-09-28 | Peter Kazanzides | Added some UDP info |
