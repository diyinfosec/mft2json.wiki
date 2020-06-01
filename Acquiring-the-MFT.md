## Overview
There are many tools available to do this. 

## Some tools to acquire the MFT:
[TSK](https://github.com/sleuthkit/sleuthkit):  
`icat \\.\e: 0 > e_drive_mft.bin`

[RawCopy](https://github.com/jschicht/RawCopy):  
`RawCopy64.exe /FilenamePath:E:0 /OutputPath:G /AllAttr:1`

FTK Imager:
< TODO >

Windows does allow direct disk access (at least for now), so building this functionality in Python is also pretty straightforward. mft2json includes a pythonic implementation of icat which can be used to dump the MFT. 

## Approach
To acquire the $MFT file you need to do the following:
* Open the volume is direct disk access mode. 
* Read the boot sector. The boot sector contains a pointer to the MFT. 
* Go to the MFT location. This will have the MFT record of the $MFT file. 
* Parse this MFT record and dump the data attribute. 

