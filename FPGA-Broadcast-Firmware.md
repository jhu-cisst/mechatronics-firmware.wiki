## About
Starting with Rev 4, the firmware supports using asynchronous broadcast to reduce general I/O time. At JHU, this enables us to run a four arm da Vinci system at 6 kHz.

There are three supported protocols:

* PROTOCOL_SEQ_RW: sequential (individual) read and write to each board
* PROTOCOL_SEQ_R_BC_W: sequential read from each board, broadcast write to all boards
* PROTOCOL_BC_QRW: broadcast query, read, and write to/from all boards

The Amp1394 software will use PROTOCOL_SEQ_RW if any connected FPGA board has firmware Rev 3 or below. It will use PROTOCOL_SEQ_R_BC_W (broadcast writes) if all connected FPGA boards have firmware Rev 4 or higher. With firmware Rev 4 or higher, it is also possible to use PROTOCOL_BC_QRW, where the PC sends a "query" broadcast message which causes all FPGA boards to send their feedback information; this feedback is cached on all FPGA boards, so the PC can then read all feedback from a single board (this board is called the Hub). This protocol is not the default due to some reported hardware issues described below, but can be enabled via software.

**NOTE**  
Some FireWire cards have been reported (http://tinyurl.com/mwhq8ap) to have implementation issues and may drop packets, e.g. Ricoh R5C832 card used on Lenovo T530. If you meet issues like packet dropping, please try uncomment code block in FirewirePort::ReadAllBoardsBroadcast(void) to use this firmware. Note, if you have this issue, very likely you cannot verify the firmware using _pgm1394_. 


## Broadcast Protocol 
![Broadcast Protocol](assets/broadcast_model.png)  
The protocol contains the following major steps  
 * PC sends special broadcast quadlet write packet to trigger broadcast read.  
 * FPGA broadcasts its status out sequentially based on node id (TDMA like)   
 * FPGA caches status locally   
 * PC uses asynchronous read to read all boards status   
 * PC does computation  
 * PC broadcasts write commands  
 * FPGA extracts command data targeted at it   

NOTE: 
* all boards are hub-capable 

## Packet Format 

### Broadcast Packet from PC
Packet format 
```
| dest_id = 0xFFFF | tl  |rt| tcode| pri |     tcode = 0x1  pri != 0xA
| src_id = Node_pc |     0xFFFF          |  
|     0xFF00 0000                        | 
|    data_len      |  ext_code = 0x0000  |
|             header_CRC                 |
|             data block                 |     
|               ......                   |
|           last data block              |
|              data CRC                  |
```
NOTE:
 * Packet type: block write request 
 * dest addr = 0xFFFF FF00 0000 
 * data in broadcast mode need to set bit 27-24 to be targeted board's board ID, note this is different from regular packet 
 * Link: [Interface Spec](https://github.com/jhu-cisst/mechatronics-software/wiki/InterfaceSpec)

### Broadcast Packet from FPGA
Packet format 
```
| dest_id = 0xFFFF | tl  |rt| tcode| pri |     tcode = 0x1  pri = 0xA
| src_id = Node_pc |     0xFFFF          |  
|     0xFFX0 0000                        |     X is the FPGA bid (rotary switch)
|    data_len      |  ext_code = 0x0000  |
|             header_CRC                 |
|      seq no.     |  board exist flag   |
|             data block                 |     
|               ......                   |
|           last data block              |
|              data CRC                  |
```
NOTE:
 * Pri must be set to 0xA. Pri is not used in cable environment in usual application and is reused here to distinguish between block broadcast packet from PC or FPGA node. 
 * dest addr = 0xFFFF FFX0 0000, X should be set as FPGA bid ID
 * a sequence number is included for safety check 
 * data block format is same as block read response, see [Interface Spec](https://github.com/jhu-cisst/mechatronics-software/wiki/InterfaceSpec)

### Hub Memory Format 
Hub memory is allocated as a 2048 bytes memory block with 9-bit address bit, each data is a quadlet. The high four address bits [8:5] is for FPGA board ID. Thus each FPGA needs to broadcast its status data block to its reserved address. See HubReg.v 

## Notes for Programming 
* Hub node is automatically set as the last board added to the board list 
* Use _ReadAllboardsBroadcast_ & _WriteAllboardsBroadcast_ instead _ReadAllBoards_ & _WriteAllBoards_