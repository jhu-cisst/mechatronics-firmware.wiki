### [Rev 7.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/Rev7)
 * Ethernet support (for FPGA V2.X). The Ethernet port should be configured for "link local", which assigns a default address of 169.254.x.x.
   * Supports UDP and raw Ethernet frames, which get forwarded to/from the local FireWire network.
   * Implements ARP for IP address resolution
   * Supports ICMP echo (for ping).
 * Changes to the real-time block read and write formats. As a result, the broadcast read/write protocols require that all (or no) FPGA boards have Firmware Rev 7 (i.e., cannot have mix of Rev 7 and older firmware, unless using the less efficient sequential read/write protocol):
   * Added power/relay control register to real-time block write, so that it does not need to be sent as a separate quadlet write.
   * Increased the number of fields in the real-time block read to improve encoder velocity estimation.
   * Changed "broadcast read" to read real-time data for active boards only, rather than always reading data for 16 boards.
   * Added extra quadlet with timing information at end of broadcast read response packet.
 * Added support for 1-wire interface to Dallas DS2505. This requires the bidirectional transceivers available in QLA Rev 1.4+. When enabled, the 1-wire interface uses DOUT3 and DIR34, which is the direction control line for DOUT3/DOUT4. This interface can be used to read the instrument name from the DS2505 chip inside da Vinci instruments.
 * Changed Status/Control Register bit 20, which is masked by bit 21, from "software reset" to "reboot". Setting bits 20 and 21 will cause the FPGA to reboot. This is especially useful after programming a new version of firmware.
 * Initialize encoder counter to midrange (0x800000), rather than 0, to avoid possible overflow on startup.
 * Changed initial watchdog period from 0xffff (341 msec) to 0x1680 (30 msec).
 * Added state of IO1[8] to digital input; this FPGA input is not currently connected on the QLA.
 * Implemented Configuration ROM (checked by Linux, as reported by "dmesg").
 * Added real-time data collection capability.
   * Setting/clearing bit 30 on the commanded motor current (DAC value) starts/stops collection of measured motor currents on that channel, at the ADC sampling rate of ~118 kHz.
   * Data collection can only be active on one channel at a time.
   * Data collection status returned in quadlet 3 (with measured temperature) in real-time block read packet.
 * Added waveform table, which allows PC to upload precisely timed waveforms to be output by any QLA digital outputs.
 * Removed `eth1394` bit from status register (was never used).

### [Rev 6.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/Rev6)
 * Improved Ethernet support (for FPGA V2.X)
 * Improved efficiency of FireWire broadcast protocol by skipping boards that are on the bus, but not used by the current configuration.
 * Improved timeliness of velocity estimation by measuring time between all encoder edges (e.g., A-up to A-up, A-down to A-down, B-up to B-up, B-down to B-down) and by providing additional data to enable the higher-level software to estimate acceleration from the backward difference of the last two velocities. Increased time measurement clock from 768 kHz to 3.072 MHz for better resolution and increased range from 16 bits to 22 bits (for time between encoder edges of same type).
 * Corrected PWM and single-shot behaviors on digital outputs for QLA Rev 1.4+
 * Added bit to status register to indicate motor voltage fault, MV-FLT (QLA Rev 1.4+)
 * Clear Watchdog Timeout (bit 23) and Feedback Current Check (bits 7-4) when enabling board power or amplifier power. In prior versions of the firmware, these bits were cleared by any write command and thus could easily be missed.

### [Rev 5.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/Rev5)
 * There are now two versions of firmware:  FPGA1394-QLA (for FPGA V1.X) and FPGA1394Eth-QLA (for FPGA V2.X, with Ethernet connector). The FPGA pin assignments are different so the firmware is not interchangeable.
 * Added register for Ethernet IO and Status; most significant bit is '1' if Ethernet firmware is present; '0' otherwise.
 * Reversed order of digital outputs to match schematics.
 * Auto-detect whether digital output is Open Drain (MOSFET) or bi-directional transceiver.
 * Added support for PWM and single-shot behaviors on digital outputs.

### [Rev 4.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/Rev4)
 * Improved estimation of velocity from encoder feedback 
 * Added support for broadcast communication between PC and FPGA boards 
 * Added Encoder A, B, I input state to digital feedback (0x0A)
 * Added 25AA128 module (PROM on QLA board): byte R/W and block R/W
 * Initial support for USB virtual COM port -- echos received character 
 * Changed FireWire address for FPGA prom from 0xC0 to 0x2000 

### [Rev 3.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/FPGA1394_QLA/Rev3)
 * Changed feedback motor current check that was introduced in Rev 2
   * Disable motor power if magnitude of measured current is more than 440 mA larger than commanded current for 50 msec, except when:
     * Measured motor current is small (less than 150 mA)
     * Commanded motor current is within 440 mA of maximum value 
 * Added bits to status register to indicate when motor power turned off due to feedback current check (bits 7-4)
   * Bits are cleared by any write to the board, so it is possible to miss them (same is true for watchdog timeout)

### [Rev 2.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/FPGA1394_QLA/Rev2) 
 * Watchdog
   * Turn on watchdog by default (default watchdog is 340 ms)
   * Turn off auto reenable amplifier (need new data to reenable) 
 * Add 40 ms sleep after board power enable
 * Check feedback motor current against command motor current
   * disable amplifier if current error is more than 900 mA  

### [Rev 1.0](https://github.com/jhu-cisst/mechatronics-firmware/tree/FPGA1394_QLA/Rev1)
 * Initial release 