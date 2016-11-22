## About
This page documents how to install Xilinx ISE and USB cable driver on Linux (Ubuntu).

## Download
Download from Xilinx website:   
http://www.xilinx.com/support/download.html

## Install 
```
# change permission if necessary
chmod +x xsetup
# run installer
./xsetup
```

## Set Environment Variables
Add the following function into your ~/.bashrc file, and call this function `loadXilinx` from terminal whenever you need to load environment variables for Xilinx. 
```sh
function loadXilinx() {  
    # use settings32.sh if your system is 32-bit                                                    
    if [ -f /opt/Xilinx/13.4/ISE_DS/settings64.sh ]; then                    
        . /opt/Xilinx/13.4/ISE_DS/settings64.sh                              
    fi                                                                       
}
```

## Install USB Cable Driver
This is the tricky part. I found this http://www.rmdir.de/~michael/xilinx/ working on my setup.  
* Setup
  * ISE: 13.4
  * OS: Ubuntu LTS 12.04 64-bit  
  * USB Cable: 
    * http://www.digilentinc.com/Products/Detail.cfm?Prod=XUP-USB-JTAG

* Install
  * Download the tar.gz & unzip  
  * compile (make)  
  * Setup (e.g. udev rules for USB permission)  
```
#NOTE: replace /opt/Xilinx/13.4/ISE_DS/ISE with correct path
sudo ./setup_pcusb /opt/Xilinx/13.4/ISE_DS/ISE/
```

## Run programs
Make sure all the environment variables have been set up before you try to start any Xilinx programs. 

```
# ISE 
ise
```

## Reference
* http://www.rmdir.de/~michael/xilinx/
* https://github.com/lerwys/Installation_instructions/blob/master/FPGA_TOOLS_log

## Contact
Zihan Chen  
zihan.chen at jhu.edu