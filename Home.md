## About
This is a git clone of https://trac.lcsr.jhu.edu/mechatronics firmware. See http://jhu-cisst.github.io/mechatronics/ for details. The FPGA_QLA project includes firmware written in Verilog. 

## List of branches
* **master**: master branch
* **diagnostic**: diagnostic firmware, the DAC output is controlled by rotary switch 
* **chipscope**: includes all generated ICON and ILA cores for debugging
* **broadcast**: play ground for broadcast communication 

## Files 
* **Generated**: generated .mcs file for program 
* **Simulation**: test bed file + old .do file
* **Veriog**: verilog for all modules 
* **Chipscope**: chipscope project for debug purpose
   * some data bus and names 
* **ipcore_dir**: generated ip cores 
* **FPGA1394_QLA.ipf**: download file 
* **FPGA1394_QLA.xise**: project file 


## Documentation
* [How to install Xilinx ISE on Linux](wiki/Install-Xilinx-ISE)
* [FPGA Debug: ChipScope](wiki/FPGA-ChipScope)
* [How to program the FPGA controller board](wiki/FPGA-Program)
* [FPGA Broadcast Firmware](wiki/FPGA-Broadcast-Firmware)
* [FPGA firmware release note](wiki/FPGA-Firmware-Release-Notes)

#### Ethernet-to-FireWire (Experimental)
* [Eth1394 Firmware](wiki/Eth1394-Firmware)
* [Eth1394 Packet Format](wiki/Eth1394-Packet-Format)
* [Eth1394 Simulink Real-Time](wiki/Eth1394-SimulinkRT)
* [Eth1394 Performance](wiki/Eth1394-Performance)

## Reference
* List of xilinx file suffixes: 
   * http://tinyurl.com/nbqhuna

### Tags 
Because this project is ported form SVN, Rev 1 to 3 are tagged following svn convention.  
Starting from Rev 4, we will use git way to tag releases, which is to create tag for each release. 

### git svn notes

Check [here](https://github.com/jhu-cisst/cisst/wiki/Getting-started-git) for how to use git: 

If you want to commit back to svn repository, please add the following section to your .git/config file.  
NOTE: please replace authorsfile path to match your authors path 
 
```git
[svn-remote "svn"]
    url = https://svn.lcsr.jhu.edu/mechatronics     
    fetch = trunk/Firmware:refs/remotes/trunk 
[svn]
    authorsfile = /home/zihan/dev/mechatronics/firmware/authors.txt

```