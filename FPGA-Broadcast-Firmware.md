## About
A special version firmware supports using asynchronous broadcast to reduce general I/O time. 
```
   /    FPGA  \
PC ---  FPGA --  HUB 
   \    FPGA  / 
```
The process contains four major steps 
1. PC broadcast write commands to all FPGA boards 
2. FPGA extracts information targeted at it and broadcast its status at a fixed time offset
3. HUB capable node caches broad information
4. PC requests state for all boards at once from HUB capable node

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
```
reg[31:0] hub_mem[15:0][15:0];    // memory for storing FPGA boards data 
```
* 32-bit(quadlet) two dimensional array caches FPGA board status 
* 1st index is board ID
* 2nd index is for data index 

## Notes for Programming 
* Hub node is automatically set as the last board added to the board list 
* Use _ReadAllboardsBroadcast_ & _WriteAllboardsBroadcast_ instead _ReadAllBoards_ & _WriteAllBoards_
* A dummy WriteAllboardsBroadcast is required to jump start the data pipeline 
