## About
A special version firmware supports using asynchronous broadcast to reduce general I/O time. At JHU, we are able to run a four arm da Vinci system at 6 kHz. 

## How to Install
* Upgrade firmware to Rev. 4 
  * Download firmware from 
  * Download Amp1394 from mechatronics-software
  * Download firmware to FPGA boards 
* Software 
  * Update Amp1394 library 
  * The broadcast mode will be turned on by default, assuming all boards have been upgraded to Rev. 4 firmware 
  * To disable broadcast mode, use _FirewirePort.SetUsebroadcast(false)_ 

**NOTE**  
Some FireWire cards have been reported (http://tinyurl.com/mwhq8ap) to have implementation issues and may drop packets, e.g. Richo R5C832 card used on Lenovo T530. If you met issues like packet dropping, please try uncomment code block in FirewirePort::ReadAllBoardsBroadcast(void) to use this firmware. Note, if you have this issue, very likely you can not verify firmware using _pgm1394_. 


## Broadcast Protocol 
The following figure summarizes the protocol. 
![Broadcast Protocol](https://raw.github.com/wiki/jhu-cisst/mechatronics-firmware/assets/broadcast_model.png)

The process contains the following major steps  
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