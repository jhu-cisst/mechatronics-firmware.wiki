## About
This is a git clone of https://trac.lcsr.jhu.edu/mechatronics firmware. See https://trac.lcsr.jhu.edu/mechatronics/ for details. The FPGA_QLA project includes firmware written in Verilog. 

## List of branches
* **master**: master branch, which syncs with https://svn.lcsr.jhu.edu/mechatronics/trunk/Firmware/
* **diagnostic**: diagnostic firmware, the DAC output is controlled by rotary switch 
* **chipscope**: includes all generated ICON and ILA cores for debugging

## git svn notes

Check [here](https://github.com/jhu-cisst/cisst/wiki/tutorial_start_git) for how to use git: 

If you want to commit back to svn repository, please add the following section to your .git/config file.  
NOTE: please replace authorsfile path to match your authors path 
 
```git
[svn-remote "svn"]
    url = https://svn.lcsr.jhu.edu/mechatronics     
    fetch = trunk/Firmware:refs/remotes/trunk 
[svn]
    authorsfile = /home/zihan/dev/mechatronics/firmware/authors.txt

```