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