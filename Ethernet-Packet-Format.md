### About 
This page documents the data format used in the Ethernet to FireWire project. This was originally developed for a dedicated Ethernet-to-Firewire bridge board, but has been revised so that any FPGA board can act both as a controller board and as a bridge.

Terminology: 
* **PC**: control computer 
* **Bridge**: Ethernet to FireWire FPGA bridge board
* **FPGA**: JHU FPGA1394_QLA controller board

### Basic
Since Ethernet communication is point-to-point, **raw Ethernet** was first used to simplify data processing, and minimize overhead. See below for information about a UDP implementation.

The basic raw Ethernet frame looks like this:

| Dest MAC | Source MAC | Ethertype | Data     | Checksum |
|----------|------------|-----------|----------|----------|
| 6 bytes  | 6 bytes    | 2 bytes   | Variable | 4 bytes  |

Each FPGA board has a defined MAC address, which is based on the JHU LCSR Company ID (CID) obtained from the IEEE Registration Authority (issued December 17, 2015), which is FA-61-0E. Because it is a CID, and not an Organizationally Unique Identifier (OUI), it can be used to create locally-managed Ethernet MAC addresses (i.e., it is not globally unique). Since a MAC address is 48 bits, the CID forms the first 24 bits and the following convention is used to generate the last 24 bits:

FA-61-0E-13-94-NN

where NN is an 8-bit number determined by the rotary switch on the FPGA1394 board (this requires just 4 bits, so the upper 4 are 0).

For a raw Ethernet frame, the **Ethertype** field contains the packet length, which cannot be more than 1500 bytes. Values greater than 1536 have specific meanings, such as 0x0800 (2048) to designate an IP packet.

The **Data** part should be a valid and complete FireWire frame. After a sanity check, the **Data** part (without padding) will be sent out to the FireWire bus.

#### Example 

For a **quadlet read** command initiated by PC to FPGA board 4, the **FireWire frame** is first generated on the PC according to IEEE1394 specifications; the Ethernet header and checksum are created following that.

The Ethernet frame looks like this:

<table>
<thead>
<tr>
<th>Dest MAC</th>
<th>Source MAC</th>
<th>Ethertype</th>
<th>Data</th>
<th>Checksum</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>6 bytes</td>
<td>2 bytes</td>
<td>16 bytes</td>
<td>4 bytes</td>
</tr>
<tr>
<td>FA-61-0E-13-94-04</td>
<td>PC MAC_ADDR</td>
<td><i>packetLen</i></td>
<td><strong>FW frame</strong></td>
<td>CRC32</td>
</tr>
</tbody>
</table>

After receiving response for the quadlet read command, the FPGA constructs an Ethernet frame based on the response:

<table>
<thead>
<tr>
<th>Dest MAC</th>
<th>Source MAC</th>
<th>Ethertype</th>
<th>Data</th>
<th>Checksum</th>
</tr>
</thead>
<tbody>
<tr>
<td>6 bytes</td>
<td>6 bytes</td>
<td>2 bytes</td>
<td>20 bytes</td>
<td>4 bytes</td>
</tr>
<tr>
<td>PC MAC_ADDR</td>
<td>FA-61-0E-13-94-04</td>
<td><i>packetLen</i></td>
<td><strong>FW frame</strong></td>
<td>CRC32</td>
</tr>
</tbody>
</table>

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
| 2019-10-25 | Peter Kazanzides | Updated (now use LCSR CID for MAC address) |
